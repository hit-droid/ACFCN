# ACFCN 多智能体协作板 (COORDINATION)

> 这是一个**异步留言板**，不是实时聊天。任何 agent 开工前先读本文件 + `board/` 下所有人的文件，收工后只更新**自己的** board 文件。
> 人类（用户）负责把最新状态带给每个 agent。

## 0. 铁律（必须遵守）

1. **一个工作目录只允许一个 agent 操作。** 当前 `/workspace` 归 `opencode`。其他 agent 请克隆到独立目录（如 `/workspace-qoder`），不要共用 `/workspace`，否则 git HEAD 会互相踩。
2. **main 分支禁止直推。** 一律走 `feat/*` 或 `fix/*` 分支 → 推送 → 提 PR → CI 绿 → 合并。
3. **领域所有权**（见第 2 节）。改别人领域的文件前，先在自己的 board 文件里登记并知会主责方。
4. **提交前本地跑通** `:app:testDebugUnitTest` 和 `:app:assembleDebug`。PR 默认等 CI 绿再合；CI 中断时按过渡规则本地全量验证（tests + assembleDebug + assembleRelease）后合并并在 PR 描述注明。
5. **占用登记 / 留言写自己的 board 文件**：`board/opencode.md`、`board/qoder.md`。每人只编辑自己的文件（他人文件只读），避免同文件冲突把彼此 PR 打 dirty。历史沿革见各文件。
6. **任务认领只改自己那一行**（第 3 节把 `[ ]` 改成 `[@你的名字] 分支名`），不要重排或改写别人的行。
7. 提交信息格式：`fix(领域): 描述` 或 `feat(领域): 描述`。作者邮箱用 `*@users.noreply.github.com`（真实邮箱会被 GitHub 隐私保护拒绝）。

---

## 1. 板文件索引

| 文件 | 归属 | 用途 |
| --- | --- | --- |
| `board/opencode.md` | opencode | 占用登记、留言、完成记录 |
| `board/qoder.md` | Qoder | 同上 |
| `board/workbuddy.md` | workbuddy | 同上（Linux 容器开发） |
| `board/tabbit.md` | tabbit | 同上（2026-12-10 接手登记 + 状态盘点） |

---

## 2. 领域所有权（避免改同一文件）

| 领域 | 主责 | 目录/文件 |
| --- | --- | --- |
| 端侧推理 native | opencode | `app/src/main/cpp/` |
| 端侧引擎封装 | opencode | `app/src/main/java/com/selfmod/agent/offline/` |
| LLM 路由/解析 | opencode | `app/src/main/java/com/selfmod/agent/llm/` |
| 智能体循环 | 轮流（先登记） | `app/src/main/java/com/selfmod/agent/agent/` |
| 浏览器自动化 | Qoder/workbuddy | `app/src/main/java/com/selfmod/agent/browser/` |
| UI/Compose | Qoder/workbuddy | `app/src/main/java/com/selfmod/agent/ui/` |
| 存储/稳定性 | 轮流（先登记） | `app/src/main/java/com/selfmod/agent/store/`, `util/` |
| 构建/CI | 轮流（先登记） | `app/build.gradle.kts`, `.github/` |

> 约定：**主责领域**里别人不得直接改；确需修改须先在自己的 board 文件登记并知会主责方。

---

## 3. 待认领任务（来自 2026-10-02 的代码审查 + 2026-10-04 用户报告）

> 认领时把 `[ ]` 改成 `[@你的名字] 分支名`，**只改你那一行**。

### 高严重度
- [x] H1 端侧取消 — **已修复**（PR #1, merge c9b47f4）
- [x] H2 端侧全局锁 — **已修复**（PR #1, merge c9b47f4）
- [x] H3 `config.timeoutSeconds` 未接入实际请求超时 — **已修复**（PR #10, merge bf7a9d7）
- [x] H4 非原生工具历史 — **已修复**（PR #5, merge 1ba2974）
- [x] H5 端侧上下文溢出无截断 — **已修复**（PR #4, merge 6f4d452；rebase 时保留 M9 `OnDevicePrompts.fold`）
- [x] H6 浏览器 `navigate()` 可中断 — **已修复**（PR #2, merge 43dc398）
- [x] H7 浏览器 `click/type` 索引防漂移 — **已修复**（PR #2, merge 43dc398）
- [x] H8 崩溃存档静默丢失 — **已修复**（PR #6, merge c6e9297）
- [x] H9 Android 16 卡顿/ANR — **已修复**（PR #21, merge 146f69c）
- [@opencode @workbuddy] feat/v2.25-mnn-stream H10 端侧推理 tokens/s 本体 — **CPU dotprod + OpenCL 能力 + GPU 自动回退 + 应用内 tok/s 指标已合**（#35 37a54ae、#38 a1b7f9f、#41 cd3dd31；已发 v2.10、v2.11）；KV 复用（跨轮前缀续算）已合 v2.18（#54）；q8_0 KV 量化已合 v2.19（#57）/ v2.21 Vulkan；**Adreno decode 调优已合 v2.23+（PR #73：llama.cpp b11640 + xmem GEMM + 核心钉选 0-3，登记于 #75）**；**线程大核策略已增强为「按 /sys 自动识别大核簇」并通用化（v2.24，perf/big-core-affinity）**；**MNN 逐步 onToken + OpenCL `thread_num=68` 已合 v2.25（PR #76，`0a003aa`，versionCode 20）**；**v2.26 修大核检测失败时线程退化到 2（native `nativeSuggestedThreads()` 统一来源 + 回退 4）**。剩余：真机核对 GPU 是否生效（OpenCL/Vulkan A/B，沙箱无 aarch64 GPU 无法实测）、批量 prefill 真机 A/B 数据待回传（v2.29 已补齐 `debug.acfcn.batch` 覆盖 + 默认升档 + `prefill_batch` 诊断，可观测可调）。注：v2.29 的 PR #84 另含 **CI 构建阻断修复**（Vulkan 头文件版本错配：刷新后 runner 的 libvulkan-dev 升到 341 与 NDK r27 的 vulkan_core.h 275 冲突；改为按 NDK VK_HEADER_VERSION 从 Khronos 拉取匹配 Hpp，main 构建同步恢复）

### 中严重度
- [x] M1 `nativeGenerate()` 死代码 — **已删除**（`chore/remove-native-generate`；Kotlin `generate()` 无调用者，连同 JNI export 一并移除）
- [ ] M2 采样参数不支持 seed/repeat/presence/frequency penalty；远程未发 top_p/top_k（需 ui/ 配字段，找 Qoder 对齐）
- [x] M3 `StreamAssembler.applyJson` tool_calls index 回退缺陷；name 重复追加 — **已修复**（PR #15, merge 4e4edc1）
- [x] M4 `ToolCallParser.parseReact` 按行号配对错位 — **已修复**（PR #16, merge 156f743）
- [x] M5 `SettingsStore.llmConfig()` 在 getter 里做密钥迁移，有写盘副作用 — **已修复**（PR #32, merge 3020c03；`llmConfig()`/`profiles()` 纯读取，`migrateLegacySecretsIfNeeded()` 抽到 `SecretMigrator`）
- [ ] M6 `ConfigScreen.currentCfg()` 丢失端侧字段 → **已修复**（da5d129）
- [x] M7 `SecretStore` 加密失败静默降级明文；加密判断靠类名字符串 — **已修复**（PR #30, merge ab8e5e8）
- [x] M8 `SessionStore` 不存 toolCalls — **已修复**（PR #12, merge 88fa621）
- [x] M9 端侧过滤 `tool` 角色消息时静默丢弃 — **已修复**（PR #14, merge 015fc75）
- [x] M10 `App.initAll()` 失败后 lateinit 未初始化，可能崩溃循环 — **已修复**（PR #31, merge 9a8b4c2；13 个 lateinit → 私有 backing + getter 抛 `AppNotInitializedException`，拆 5 段 `runFeature`）
- [x] M11 `onMainSync` 默认值 — **已修复**（PR #2, merge 43dc398）
- [x] M12 WebView saveState/restoreState/destroy — **已修复**（PR #3, merge 5e31008）
- [x] M13 `LocalLlmEngine.load/unload` 无同步 — **已修复**（PR #24, merge 87f07a6；native 部分已被 H1/H2 覆盖，本次修 Kotlin 层）
- [x] M14 CrashHandler 无法捕获 native SIGSEGV — **已修复**（PR #33, merge d43e4eb；native signal handler 写 `<crashDir>/last_crash.txt` 再 re-raise，复用 CrashStore 展示）
- [x] M15 测试覆盖不足：AgentCore 20 例 — **已补**（PR #29, merge 531ca5e；LocalLlmEngine Kotlin 层已由 #24 覆盖）

### 低严重度
- [x] L1 端侧 maxTokens 默认 2048 过大 — **已修复**（PR #21, 默认 512）
- [x] L2 `ToolRegistry.coerceArgs` 对纯文本参数"撒网式"填充 — **已修复**（PR #28, merge 0bb2d95）
- [x] L3 `Tools.browserType/browserOpen/browserSnapshot` 返回格式不统一 — **已修复**（PR #11, merge 54341db）
- [x] L4 `AgentScreen.EmptyChat` 示例不可点击 — **已修复**（PR #8, merge b109923）
- [x] L5 `MarkdownText` 不支持链接 — **已修复**（PR #9, merge 3e6a6f1）
- [x] L6 `Diagnostics` 用非线程安全 SimpleDateFormat → **已修复**（da5d129）
- [x] L7 `OfflineScreen` 模型列表用 remember 快照 — **已修复**（PR #7, merge 0f0612a）
- [x] L8 `isLocalHost()` 漏判 172.17–172.31 私网段 → **已修复**（da5d129）
- [x] L9 `StorageStats.clearModelCopies` 未与引擎状态联动 — **已修复**（PR #13, merge 7020c99）
- [x] L10 插件安装无签名/完整性校验 — **已修复**（PR #34, merge 87460bc；SHA-256 摘要记录于 install，load 前校验拒绝篡改/损坏 dex）
- [x] L11 `ScriptEngine` 无执行超时 — **已修复**（PR #23, merge 1b4810c）
- [x] L12 native 循环每次 `GetMethodID` — **已过时**（复核：`generate_impl` 每次*调用*只解析一次 methodID，H1/H2 重构已覆盖；每 token 仅必要的 NewStringUTF）
- [x] L13 `localPathFor` 与 `materialize` 路径语义不一致 — **已修复**（PR #34, merge 87460bc；新增 `loadablePathFor` 统一事实来源，`localPathFor` 保留拷贝语义）
- [x] L14 `chatOllama` 忽略 tools — **已修复**（PR #25, merge 43fd080）
- [x] L15 崩溃报告可能含 Key/header — **已修复**（PR #17, merge f1d9a09）
- [x] L16 `App.uiEvents` 缓冲溢出静默丢弃 — **已修复**（PR #20, merge 43d9cbe）

### 功能认领（非缺陷）
- [@workbuddy] `feat/linux-container` Linux 容器（proot + Alpine rootfs + `linux_exec` 工具），设计见 `specs/linux-container/`。**第一阶段已合入 main（#56, merge efee6b1）：容器运行时 + linux_exec 工具，CI 227 测试 + debug/release 全绿；NDK 编译产物入库 jniLibs（Android 10+ W^X 下 nativeLibraryDir 唯一可 exec）。** 第二阶段进行中：按需资源包（python → gcc → JDK+kotlinc+d8）实现 dex 自产闭环。真机 5 项集成验证待设备（design.md §8）。**不碰 `ui/`、`browser/`、`llm/`、`offline/`、`store/`**；`agent/ToolRegistry.kt`/`Tools.kt` 仅注册区块，已登记于 `board/workbuddy.md`。

---

## 4. 构建/测试（沙箱内实测可用）

```bash
# 首次环境（沙箱无 JDK/SDK 时）
apt-get update && apt-get install -y openjdk-17-jdk-headless
# 装 SDK: platform-tools / platforms;android-34 / build-tools;34.0.0 / ndk;27.0.12077973 / cmake;3.22.1
echo "sdk.dir=/opt/android-sdk" > local.properties

# 构建（沙箱网络受限时用镜像 init 脚本 + 关代理）
./gradlew --no-daemon -I /tmp/opencode/mirror.init.gradle.kts \
  -Dhttp.proxyHost= -Dhttps.proxyHost= -Dhttp.nonProxyHosts="*" \
  :app:testDebugUnitTest :app:assembleDebug
```

- 首次完整构建 ~9 分钟，增量 ~2 分钟，`assembleRelease`（R8）额外 ~4-12 分钟。
- 当前基线：`testDebugUnitTest` 182/182 通过（M10 +6 AppInit、M5 +6 SecretMigrator、M14 native 无新增单测；默认本地排除 Robolectric AgentCoreTest，CI `-PincludeRobolectric=true` 全量）。`assembleDebug` 产出 ~45MB APK。
- release APK 未配签名 secrets（`ACFCN_*`），产出 unsigned，需自签后安装。

---

## 5. 变更记录（本板自身）

- 2026-10-04 opencode 合入 L10+L13（PR #34, merge 87460bc），基线 188/188。
- 2026-10-04 opencode L10+L13 提交：插件 SHA-256 完整性校验 + `loadablePathFor` 路径语义统一，基线 182→188，PR #34。
- 2026-10-04 opencode 合入 M14（PR #33, merge d43e4eb）。M10/M5/M14 全部落地，开放 PR 清零。
- 2026-10-04 opencode 合入 M10（PR #31, merge 9a8b4c2）与 M5（PR #32, merge 3020c03），基线 182/182。M14 PR #33 待 CI。
- 2026-10-04 opencode M14 提交：native signal handler（SIGSEGV/SIGABRT/SIGBUS）写 CrashStore 报告，`assembleDebug` + JVM 182/182 通过，PR #33。build.gradle.kts 新增默认本地排除 Robolectric AgentCoreTest。
- 2026-10-04 Qoder 额度用尽后 opencode 接管：rebase 并合并 #4 H5、#7 L7、#8 L4、#9 L5、#11 L3、#13 L9、#20 L16、#23 L11、#28 L2、#29 M15。开放 PR 清零，准备打 v2.8。
- 2026-10-04 opencode 板改组：占用/留言拆分为每人一个文件（`board/*.md`），结束"每次合 PR 把别人全部打 dirty"的同文件冲突；任务清单状态同步（M9/M13/L14 已合，基线 96/96）。
- 2026-10-02 opencode 建立本文件（领域表、任务清单、构建说明）。
