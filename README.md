# 专业级加密（Professional Encryption）

> 双语说明：下面内容同时包含中文与英文（English）。
> 当前版本 / Current version：**v0x08**（密文格式仍为 `v0x03`，旧密文可直接解密）

在线使用 / Live demo：**https://mcsc2009.github.io/professional-encryption/**

## 简介 / Overview

这是一个基于浏览器的流式加密工具（HTML/JS），提供：

- AES-256-GCM 分块加密（逐块流式处理，零拷贝保存）
- 链式 HMAC（每块 HMAC 链接）用于篡改检测
- PBKDF2 + 可选 HKDF（密钥文件混合）用于密钥派生，分离加密与认证子密钥
- 可选 Gzip 压缩（兼容性降级）
- 支持文本与文件的加密/解密 UI，支持 .enc 文件上传用于文本解密
- 全程在浏览器本地完成，密码与明文**不会**发送到任何服务器

This is a browser-based streaming encryption demo (HTML/JS) implementing:

- AES-256-GCM chunked encryption with streaming (zero-copy saving when supported)
- Chained HMAC per-chunk for tamper detection
- PBKDF2 + optional HKDF (key-file mixing) with separate keys for encryption and MAC
- Optional Gzip compression with graceful fallback
- Text and file encrypt/decrypt UI; supports uploading `.enc` for text decryption
- Everything runs locally in the browser; passwords and plaintext are never uploaded


## 使用 / Usage

1. 打开 `index.html`（例如本地用静态服务器或直接在浏览器中打开），或直接访问在线版本。
2. 在“主密码”中输入密码（不要在不受信环境输入真实密码）。
3. 可选：加载密钥文件（加密与解密必须使用相同密钥文件）。
4. 选择迭代次数（PBKDF2），可以点击测速按钮获得推荐值。
5. 文本加密/解密：在文本页内操作，或上传 `.enc` 文件到文本解密面板（小文件推荐，超过 2MB 建议使用文件解密页）。
6. 文件加密/解密：使用文件标签拖拽或选择文件，支持 showSaveFilePicker 的浏览器会进行流式保存。

1. Open `index.html` (serve with a static server or open directly), or use the live demo above.
2. Enter a master password (do not use real secrets in untrusted environments).
3. Optionally load a key-file (must use the same file for encrypt & decrypt if used).
4. Select PBKDF2 iterations; use the benchmark button to get a recommended value.
5. For text, use the Text tab (you may upload a small `.enc` to auto-fill Base64—use File tab for large files).
6. For files, use the File tab; browsers that support `showSaveFilePicker` will save without copying to memory.

### 访问网站 / Live sites

- GitHub Pages（与 `main` 分支自动同步）：https://mcsc2009.github.io/professional-encryption/
- Netlify 镜像：https://jiamizhe.netlify.app/

## 修复记录 / Fix log

### v0x08

v0x07 用「整份读进内存」绕开了 Android 上切片 Blob 的 I/O 故障，代价是**内存占用等于文件大小**：手机端稍微大一点的 `.enc`（超过 64MB）根本读不动，等于换个姿势继续失败。

v0x07 sidestepped Android's sliced-blob I/O bug by reading the whole file into memory — which costs as much RAM as the file is big, so anything past ~64MB still failed on a phone.

- **Blob 分块 + FileReader 逐段读取**：文件按 **1MB** 切成段，每段交给 `FileReader.readAsArrayBuffer()` 读，逐段 `await`、逐段拼接。完全不碰 `Blob.arrayBuffer()` / `Blob.stream()` 这条会抛 `NetworkError` 的直通流路径
- **两种消费方式**：小文件拼接成一个 `Uint8Array`（头部解析要用）；大文件则把"分段读"直接包成 `ReadableStream`，加解密一边读一边算，**内存里同时只存在一段（1MB）**
- **手机端不再有大小上限**：以前 >64MB 直接放弃，现在 40MB、400MB 走的是同一条路，只是段数不同
- **输出侧也省一半内存**：分块结果直接 `new Blob(chunks)`，不再先拼一个大数组再拷进 Blob，峰值内存从 2× 降到 1×
- **阈值改为保护而非限制**：手机 32MB / 桌面 128MB 的整份读上限，只在"连 `slice()` 都用不了"的极端环境才生效，此时明确提示改用电脑端，而不是让页面被 OOM 杀掉
- **段间让出事件循环**：每段 `await` 之后浏览器有机会刷新进度条，长文件读取期间页面不会假死，也不容易被系统判定为无响应而掐断
- **回归验证**：在「`Blob.arrayBuffer` / `Blob.stream` / `File.stream` 全部抛 NetworkError」的模拟环境里，1MB 与 40MB 文件加解密往返字节一致（40MB 分 41 段读取，加密与解密各约 2 秒）

密文格式仍是 `v0x03`，历史 `.enc` 文件可直接解密。

- **Chunked blob reads via FileReader**: the file is cut into **1MB** slices and each slice is read with `FileReader.readAsArrayBuffer()`, awaited one at a time and stitched together. The buggy direct-stream path (`Blob.arrayBuffer()` / `Blob.stream()`) is never touched
- **Two consumers**: small files are concatenated into one `Uint8Array` (the header parser needs it); large files are wrapped into a `ReadableStream`, so encryption/decryption reads and computes as it goes and **only one 1MB slice is ever in memory**
- **No size ceiling on mobile any more**: 40MB and 400MB now take the same code path, just more slices
- **Output side too**: chunks go straight into `new Blob(chunks)` instead of being copied into one big array first — peak memory halved
- **Threshold is a guard, not a limit**: the 32MB (mobile) / 128MB (desktop) in-memory cap only applies when `slice()` itself is unavailable; in that case the tool says so and suggests a desktop browser instead of getting OOM-killed
- **Tested** with all direct blob streams monkey-patched to throw `NetworkError`: 1MB and 40MB round-trips are byte-identical (41 chunk reads for 40MB, ~2s each way)

Ciphertext format is still `v0x03`; existing `.enc` files keep working.

### v0x07

手机端选完 `.enc` 点解密，报 `解密失败: network error`。这是 Android（尤其国产浏览器与内置 WebView）对**切片后的 Blob 做 I/O** 时的老毛病：`file.slice(...).arrayBuffer()` 与 `file.slice(n).stream()` 都会直接抛 `DOMException: NetworkError`，而同一份文件整体读取完全正常。

On Android, reading a *sliced* blob (`file.slice(...).arrayBuffer()` / `.stream()`) can throw `DOMException: NetworkError`, while reading the whole file works fine.

- **手机端改为整份读入**（≤64MB）：一次 `file.arrayBuffer()` 拿到全部字节，头部解析、正文解密、进度计算全部基于内存，彻底不碰 `slice()` 与文件流
- **三级读取回退**：`file.arrayBuffer()` → `FileReader.readAsArrayBuffer()`（Chromium 里这是两条不同的底层读路径，某些定制内核只坏一条）→ 切片流式
- **加密同理**：手机端也先整份读入再喂给加密流，不再依赖 `file.stream()`
- **错误可读**：`NetworkError` / `NotReadableError` / `NotFoundError` / `QuotaExceededError` 分别给出中文说明与可操作建议（例如"文件还在网盘里，先保存到本地再选"），不再是英文异常名
- **内存擦除**：内存副本用完即覆写归零，不留在堆里

桌面端不受影响：能用 picker 就走零拷贝流式保存，大文件依然流式处理不吃内存。

### v0x06

修的是"手机上根本拿不到文件"：多数手机浏览器没有 `showSaveFilePicker`，有的甚至提供了"存在但必定立刻 reject"的桩实现。点加密只得到一句「已取消保存，未写入任何数据」——对话框没出现、文件没生成、密文根本没开始算，页面上也没有任何按钮可以继续。

Fixed a mobile-only dead end: most mobile browsers lack `showSaveFilePicker`, and some expose a stub that rejects immediately. Tapping Encrypt produced only "save cancelled, nothing written" — no dialog, no file, no button to continue.

- **手机端直接跳过 picker**：UA + 「粗指针且无 hover」双重判定，覆盖国产浏览器与内置 WebView（微信、支付宝、UC、夸克、华为、小米等），算完直接触发下载
- **结果区新增「⬇️ 保存文件（xxx KB）」按钮**：自动下载被浏览器拦掉时，用户仍有一个明确的、可点的出口；按钮文案带文件名大小，不用猜下的是什么
- **取消/失败不再是一条死路**：保存对话框没弹出或被取消时，给出「🔁 改为直接下载」，点一次即降级，本会话后续操作都直接下载，不会每次都让用户点两下
- **自动下载失败不吞异常**：`a.download` 被拦只记日志，不影响结果与按钮；下载后自动滚动到结果区，手机小屏不用手动翻
- **手机端提示改写**：不再说"建议使用 Chrome 86+"，改为说明手机端怎么把文件拿到手
- 桌面端行为不变：能用 picker 就走零拷贝流式保存，不能就降级下载

### v0x05

上一版存在四类会让工具“看起来正常、实际出错”的缺陷，本次一并修复。**密文格式未变**，历史 `.enc` 文件可直接解密。

The previous version had several defects that failed silently. All fixed here; the ciphertext format is unchanged, so existing `.enc` files still decrypt.

**保存流程 / Saving** — 使用 `showSaveFilePicker` 时，文件加密与解密**必然失败**

- `pipeTo(writable)` 默认已经关闭目标流，之后再调用 `writable.close()` 会抛 `Cannot close a CLOSED writable stream`。此时文件其实已完整写入磁盘，UI 却报“加密失败”。改为 `preventClose: true` + 显式关闭一次。
- 失败分支补 `writable.abort()`，避免密码错误或磁盘写满时留下半截 `.enc` 或半截明文。
- 保存名与源文件同名时直接拒绝——否则读写指向同一文件，`createWritable()` 截断源文件，源文件与密文一起报废。

**大文件 / Large files** — 2MB 以上的文件解密必定失败

- `DecryptStream` 原先假定 `Blob.stream()` 的 chunk 大小固定，采用“整块追加后再解析”。实测同一文件会依次吐出 64KB / 384KB / 448KB / 640KB / 1.4MB 的块，1.4MB 的块叠加已缓冲的 1MB 残块后突破 2MB 硬上限，被自身的 OOM 保护误杀。
- 改为按缓冲区剩余空间分批灌入、立即解析，峰值内存仍是那道硬上限，但不再依赖 chunk 尺寸假设。
- 加密结束时校验实际块数与头部声明是否一致，防止源文件在加密过程中被改动而产出坏密文。

**密钥文件 / Key file** — 密钥文件可能被静默跳过

- 原实现用异步 `FileReader` 读取密钥文件，而派生密钥时同步读 `keyFileBytes`。选完密钥文件后立刻点加密，实际用的是“不含密钥文件”的密钥，界面却显示“已加载”——直到解密时才报密码/密钥错误，而那时密文已落盘。
- 改为可等待的 `job + token`，四个加解密入口统一 `await`；清除密钥文件时作废仍在进行的读取，防止旧值被回填。

**安全与交互 / Security & UX**

- 拖拽区用 `innerHTML` 拼接文件名，可被 `<img src=x onerror=...>` 注入执行，改为纯 DOM + `textContent`。
- 点击拖拽区会二次触发 `input.click()`（表现为选完文件后对话框又弹一次）。
- `showSaveFilePicker` 移到 PBKDF2 之前——它依赖用户手势，约 5 秒失效，迭代次数调高就会抛 `SecurityError`；同时对 `AbortError`（用户取消）与 `SecurityError`（嵌在 iframe 中）分别处理。
- 二进制密文走“文本解密”会输出一屏乱码、存成 `decrypted.txt`，还显示成功；改为识别 `isText` 标志后拦截并指向「文件解密」。
- 指纹比较前规范化大小写与空白（原来粘贴大写或带空格的指纹会误报“数据已损坏”），非法格式单独提示。
- 迭代次数被钳制后回写输入框并告警（原来显示 5000、实际用 10000）。
- 测速 `elapsed` 为 0 时除零，`NaN` 会被写进迭代输入框。
- 头部读取上限 8KB → 256KB（文件名上限 64KB，头部最长约 131KB，长文件名会被误判为“密文损坏”）；解密输出的文件名做路径分隔符与控制字符过滤。
- 文本加密改用 `ReadableStream` 直接喂数据，避免 `writable.close()` 在无 reader 时死锁。

### 已知限制 / Known limitations

- 解密进度条读数比实际略低约 0.006%——每块有 64 字节认证开销未计入总长度，不影响正确性。
- 「清空」按钮会连同明文输入框一起清空。
- 大文本（>2MB）建议走「文件加密」页，文本页面向交互场景，结果以 Base64 呈现。

## 安全说明 / Security Notes

- 请勿在公共或不受信的环境输入真实主密码或上传敏感密钥文件。
- 密钥派生已分离为加密键与认证键（安全设计），但请确保密码强度及迭代次数足够。
- 日志系统默认关闭，启用日志将显示运行信息（避免在公开环境启用）。
- 该示例以教育和演示为主，部署到生产前请让专业安全人员进行审计。

- Do not enter real secrets in public/untrusted environments.
- Keys are derived into separate encryption and MAC keys; ensure a strong password and sufficient PBKDF2 iterations.
- Logging is off by default; enabling logs may expose sensitive runtime info—avoid in public contexts.
- This project/demo is educational. Have a security audit before production use.


## 文件 / Files of interest

- `index.html` - 主界面与全部实现（单文件演示）。

- `index.html` - Main single-file demo and implementation.


## 许可 / License

本项目采用 GNU Affero General Public License v3.0（AGPL-3.0）。详见仓库 LICENSE 文件。

This project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0). See LICENSE in the repository.

---

**许可恢复 / License restoration (audit note)**

- 中文：由于未知原因，仓库 LICENSE 的部分内容曾被意外翻译成中文。现已恢复为官方 GNU Affero General Public License v3（英文原文），以便审计。恢复提交 SHA：6423369237acd72744b86af9cf085e397f8cf296。
- English: For auditability, part of the repository LICENSE was accidentally translated into Chinese; it has now been restored to the official GNU Affero General Public License v3 (English). Restore commit SHA: 6423369237acd72744b86af9cf085e397f8cf296.


## 贡献 / Contributing

欢迎提交 issue 或 PR。请在提出安全相关问题时使用私密渠道（不要在 issue 中泄露敏感密钥或密码）。

Contributions welcome via issues or pull requests. For security-sensitive reports, contact the repository owner privately—do not post secrets in issues.


## 联系 / Contact

仓库维护者：mcsc2009

Maintainer: mcsc2009
