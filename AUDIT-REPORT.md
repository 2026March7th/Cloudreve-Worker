# Cloudreve-Worker 深度审计报告

审计范围：`src/` 下 150 个 TypeScript 源文件，重点覆盖支付、分享、认证、存储、归档、检索、管理端、分域、主备同步、缓存、上传驱动。

**结果：发现并修复 31 个问题**（high 11 / medium-high 4 / medium 14 / low-medium 2）。

**验证基线**
- 62 个测试套件全绿（新增 31 个契约测试，多数用 PGlite 真 Postgres 内核跑真 SQL，或用 esbuild 打包后真实执行被测函数）
- `npx tsc --noEmit` 通过
- EdgeOne 构建产物**逐字节可复现**（重建后 sha256 与签入值一致）

---

## 一、失效模式分类学

这是本报告最有价值的部分。**不是"修了 31 个 bug"，而是"这个项目的 bug 长什么样"** —— 按失效模式归类后，每类都有可复用的识别方法。

| 失效模式 | 数量 | 特征 | 识别方法 |
|---|---|---|---|
| 静默失败 | 8 | 不报错，只是结果不对 | 扫 `.catch(() => undefined)`、裸 `catch {}`、无校验的 `JSON.parse`；检查「操作返回成功但数据不对」的路径 |
| 越权 | 7 | 认证/授权边界漏了一道 | 追同一个数据的**所有入口**，看是否每个入口都做了相同的检查 |
| 边界 | 4 | 只在特定输入下触发 | 对解析器喂极端输入（超长、多字节、百分号转义、负数） |
| 配置脱节 | 4 | 代码自洽，但与实际数据形态不符 | **机械比对**：清单 vs 实际表/键/常量，用脚本扫源码生成两侧再 diff |
| 原子性 | 3 | 多步写操作中间有窗口 | 找「read → 判断 → write」和「step1 → step2 → step3」且无 transaction |
| 数据一致性 | 3 | 跨表/跨实体的引用被破坏 | 找共享资源的生命周期（实体、分享、直链），看每个操作是否考虑其他引用者 |
| 部署形态 | 2 | 单机正常，分域/多实例才暴露 | 假设「数据在同一库」的代码，在分域配置下逐个验证 |

### 各模式的典型样本

**静默失败**（8 个，最多也最危险）
- #6 翻页 total 退化成 0（COUNT 复用了被 LIMIT 的查询）
- #14 HashID 对非法 id 返回空串（hashids 库不抛错）
- #21 PROPFIND 超 5000 项静默截断（客户端以为目录就这么多）
- #28 TOTP 脏密钥抛 500（空数组进 importKey）
- #30/#31 分片上传不校验字节数（上传成功但文件截断）

**越权**（7 个）
- #1 转存绕过白名单、#13 组策略回落、#15 2FA 降级、#16/#17 封禁绕过、#26 回收站直链、#29 SSRF

**配置脱节**（4 个）
- #9 `currency_unit` 从不参与换算（设置项存了不读）
- #12 密钥设置键读写两份集合
- #22 主备同步清单漏 6 张表
- #23 缓存前缀多叠一层角色名

**部署形态**（2 个）
- #24 分域后主库内 JOIN 恒空
- #25 同步用空表冲掉备库

---

## 二、问题清单

| # | 问题 | 级别 | 模式 | 根因 | 修复 |
|---|---|---|---|---|---|
| 1 | 转存绕过访问白名单与 ShareDownload 权限 | high | 越权 | `resolveShareSource` 只解析源文件不校验 ACL/组权限 | 加 `shareAclAllows` + `ShareDownload` 双校验 |
| 2 | 付费分享购买非原子，可重复扣款/钱蒸发 | medium-high | 原子性 | 先查后写，并发下双扣；卖方缺失时买方被扣无入账 | 单语句 `already` + `seller_ok` CTE |
| 3 | 限次分享并发超额下载 | medium | 原子性 | 先读 remain 再扣，两并发都通过 | `reserveShareDownload` 预占后再发内容 |
| 4 | `list` 名称搜索未转义 LIKE 通配符 | medium | 边界 | `%`/`_` 被当通配符 | `escapeLike` + `ESCAPE '\'` |
| 5 | metadata 值过滤同样未转义 | medium | 边界 | 同上 | 同 #4 |
| 6 | `searchUnder` 空页 total 退化为 0 | medium | 静默失败 | COUNT 复用被 LIMIT 的查询 | 独立 COUNT 兜底 |
| 7 | `setPolicyIds` 旧列更新在事务外 | low-medium | 原子性 | 组策略切换中途失败留半套数据 | UPDATE 移入 transaction |
| 8 | tar pax 多字节文件名截断 | high | 边界 | 用 UTF-16 字符下标切 UTF-8 字节 | 按字节切片重写 `parsePax` |
| 9 | `currency_unit` 从不参与金额换算 | medium-high | 配置脱节 | 价格单位配置被忽略，金额差 100 倍 | `yuanToMinor(price, unit)` 四处统一 |
| 10 | 全文检索静默吞错 | medium | 静默失败 | `.catch(() => undefined)` 掩盖真实错误 | `ignoreStatus` 按状态码精确匹配 |
| 11 | 批量删实体破坏引用且留孤儿 | high | 数据一致性 | 直接删实体行，不查引用计数、不删对象、不退配额 | `byIds` → 过滤孤儿 → 删对象 → 退配额 |
| 12 | 密钥设置键读写两份集合 | low-medium | 配置脱节 | GET 隐藏的与 PATCH 保护的键集不同 | 共享 `SETTINGS_SECRET_KEYS` |
| 13 | 组策略空结果按调用方式分叉 | medium | 越权 | 不传 user 回落默认策略并被当成「已允许」 | 空结果统一回落 + 传 requireUser |
| 14 | HashID 编码非法 id 静默产出空串 | medium | 静默失败 | hashids 对负数/小数/超安全整数返回 '' | 先校验非负安全整数 |
| 15 | 2FA 第二步可降级为免验证 | high | 越权 | `if (secret && !validate)` 短路 | secret 缺失即拒绝，正常路径无条件校验 |
| 16 | OIDC 撞唯一约束复用账号绕过封禁 | high | 越权 | `byEmail` 不过滤 status | 复用前判 `status !== 'active'` |
| 17 | 社交登录同款封禁绕过 | high | 越权 | `byEmailWithGroup` 同 #16 | 同 #16 |
| 18 | 实体详情把回收站文件列成关联文件 | medium | 数据一致性 | `files` 无 deleted_at，回收站项未排除 | `AND NOT (file_children IS NULL AND name <> '')` |
| 19 | 策略转移破坏共享实体 | high | 数据一致性 | 原地改共享实体 source 再删旧对象 | `reference_count > 1` 时先脱钩 |
| 20 | 批量删除报错只有 URI + 保留期取错人 | medium | 静默失败 | 错误原因被丢弃；读请求者而非属主组 | 报 `URI: reason`；按 owner_id 取组 |
| 21 | WebDAV PROPFIND 超 5000 项静默截断 | medium | 静默失败 | 客户端以为目录就这么多项 | 超限回 507 + `X-Dav-Error` |
| 22 | 主备同步清单漏 6 张业务表 | high | 配置脱节 | 清单外表不同步，报告显示 0 行 | 补齐 + 契约测试自动比对 |
| 23 | 缓存清理前缀写错，一次性会话清不掉 | medium | 配置脱节 | `prefix:'session:'` 被 kvRouter 再叠角色前缀 | 改空前缀 |
| 24 | 分域下按元数据搜索完全失效 | high | 部署形态 | metadata 搬到域库且主库侧被清空 | 域库查 → 主库 ANY 过滤 |
| 25 | 分域下主备同步清空备库 | high | 部署形态 | 读空主库 → TRUNCATE 备库 → 灌 0 行 | 按 domainUrl 跳过域表 |
| 26 | 文件进回收站后直链仍可下载 | medium-high | 越权 | 软删除不清 direct_links | 签发前判回收站并 404 |
| 27 | 路径分段解码产生新分隔符 | medium | 边界 | `a%2Fb` 解成 `a/b`，对象键层级错位 | `%2F`/`%2E`/`%5C` 保留不解码 |
| 28 | TOTP 脏密钥抛 500 锁死登录页 | medium | 静默失败 | `'====='` 解出空数组，importKey 抛异常 | base32Decode 空结果返回 null |
| 29 | 节点测试与 cap 验证的 SSRF | high | 越权 | 4 处裸 fetch 用请求体/设置里的地址 | 改 `safeFetch` |
| 30 | OneDrive 分片上传静默截断 | medium-high | 静默失败 | 逐块 PUT 不校验累计 offset | 循环后校验 `offset === contentLength` |
| 31 | 又拍云上传静默截断 | medium | 静默失败 | 整流入内存一次 PUT 不校验 buf.length | 校验 `buf.length === length` |

---

## 三、审计排除项（已核查确认无问题）

为避免后人重复排查，以下曾**被怀疑但实测确认正确**：

| 模块 | 曾怀疑 | 实测结论 |
|---|---|---|
| `lib/webauthn.ts` CBOR | 数组声明超大元素数导致 DoS | 首元素即抛（0ms），循环不成立 |
| `lib/webauthn.ts` tag | 递归死循环 | 无内容时立即抛 |
| `services/passkey.ts` | 校验链不完整 | rpIdHash×2 / UP / userHandle / signCount 齐全 |
| `lib/totp.ts` | RFC 实现有偏差 | RFC 6238 附录 B 官方向量逐位吻合 |
| `lib/sevenzip.ts` `Cursor.num` | 56 位整数精度丢失 | 只在偏移 >9PB 时触发，现实不可达 |
| `lib/paths.ts` | — | （#27 已修） |
| `lib/kvRouter.pIdem` | list→get 双叠前缀 | 正是为此设计，`startsWith` 则原样返回 |
| `db/repo.ts` `ancestorPaths` | 父子同批时路径拼接中断 | 第一轮就记全目标行父指针，深链/同批都正确 |
| `lib/rateLimit.ts` | 分布式计数不准 | 原子 SQL + fail-closed + isolate 兜底 |
| `lib/cronLease.ts` | 租约泄漏导致永久卡死 | 原子 CAS + 过期回收 + holder 校验 |
| `fs.ts eachChild` | 分页 orderBy:'name' 会跳项 | 遍历源目录、写目标目录，源排序不受影响 |
| `verify-backup.mjs` | 独立解密实现与主实现漂移 | 逐字节一致（magic/IV/AAD/tag 位置） |
| `services/oidcHttp.ts` | OIDC 端点裸 fetch 无防护 | 已有 https 强制/超时/256KiB 上限/敏感请求禁重定向 |
| `storage/s3.ts` `writeChunk` | 分片长度不校验 | 带 `content-length`，传输层保证 |
| `storage/r2.ts` `writeChunk` | 同上 | `mpu.uploadPart` + `complete(parts)` 由绑定保证 |
| `storage/nodeRelay.ts` | 同上 | 转发给从节点，接收方校验 |
| `fs.ts deleteVersion` | 4 步写不原子 | 有 `collectStaleEntities` cron 兜底回收孤儿 |
| `services/search.ts` Meilisearch | endpoint 可配导致 SSRF | 管理员配置属可信输入，与 OIDC 同 |
| `routes/slave.ts` `bodyOf` | 外部 JSON 无 try | 零调用点（死代码）+ 中间件已验 HMAC 签名 |
| `db/repo.ts` 分页 | 负数 page / 超大 pageSize | `Math.max(0, page)` + `Math.min(maxPageSize)` |

---

## 四、回归护栏

31 个修复各配一个契约测试。写法上有三条固定纪律：

1. **先立事实前提** —— 例如 `sync-shard-skip` 先验证 `domainBootstrap` 确实会 `DELETE FROM`，否则修复无意义
2. **加反证** —— 例如 `cache-prefix` 用错误前缀匹配 10 个真实键、命中 0 个（直接复现 bug）；`transfer-shared` 证明「不脱钩时 3 个引用者的实体一起被搬走」
3. **用外部标准** —— TOTP 用 RFC 6238 官方向量而非自己算一遍再比

另有两个跨模块的**结构约定**被测试固定下来：
- `replicate-tables`：自动扫 `migrations/*.sql` 与同步清单比对，新增表漏加会红
- `upload-length`：五个驱动的长度保证机制成为显式契约，防止有人把 S3/R2 的保证当冗余删掉

---

## 五、PR 组织

按每 10 个一组拆分（目标要求）：

| PR | 范围 | 模式侧重 |
|---|---|---|
| #11 | 问题 1–10 | 越权 + 原子性 + 边界 |
| #12 | 问题 11–20 | 越权 + 数据一致性 |
| #13 | 问题 21–28 | 静默失败 + 部署形态 |
| #15 | 问题 29–31 | 越权 + 静默失败 |
| #14 | 问题 1–20 顺序合并版 | 免 rebase |
| #10 | 全部汇总（本报告） | — |
