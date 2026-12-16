# dsh-mobile-lite

DeepSeek Harness 桌面端旧版 native 端与 mobile UI 插件的阶段一迁移仓库。

本阶段只做旧代码原样搬运：不改写功能、不升级依赖、不向桌面端壳添加 Mobile 逻辑，也不保证独立安装、构建或测试通过。

## 迁移来源

来源仓库：<https://github.com/dsh-tauri/deepseek-harness-desktop>

| 迁移内容 | 来源 tag | 来源 commit |
| --- | --- | --- |
| `apps/native`、Android/iOS/TestFlight/native release 工作流、相关 CI 脚本与 action、`config/vitest.native.config.ts`、`docs/specs/native.md`、`LICENSE`、`THIRD_PARTY_NOTICES.md` | `v0.34.2` | `31c6e11386c7f0437de71082a8f0bdcc1fc36e20` |
| `packages/builtin-plugin-mobile-ui`、`tests/mobile-preferences.test.tsx`、`tests/mobile-ui-bundle.test.ts` | `v0.31.0-beta.1` | `66db9993b14ecf407fe8df942a4db9432a453316` |

## 文件统计

| 路径 | 文件数 | 说明 |
| --- | --- | --- |
| `apps/native` | 70 | Expo / React Native 源码、测试、资源与构建配置 |
| `packages/builtin-plugin-mobile-ui` | 22 | mobile UI 插件源码、样式、配置与包清单 |
| `tests` | 2 | 原 mobile UI 相关集成测试 |
| `config` | 1 | `vitest.native.config.ts` |
| `docs/specs` | 1 | `native.md` 旧规范快照 |
| `.github/workflows` | 7 | Android/iOS 构建、native release 与 TestFlight 工作流 |
| `.github/scripts` | 5 | mobile release 校验与 iOS TestFlight/评审脚本及测试 |
| `.github/actions` | 2 | 迁移工作流引用的 `setup-node-pnpm`、`setup-xcode` |
| 根目录 | 2 | `LICENSE`、`THIRD_PARTY_NOTICES.md` |

共 112 个迁移文件，另加本 README。工作流为：

- `build-android.yml`、`build-android-test.yml`
- `build-ios.yml`、`build-ios-test.yml`
- `release-native.yml`、`release-testflight.yml`、`review-testflight.yml`

CI 脚本为：

- `check-mobile-release.mjs`
- `ios-beta-review.py`、`test_ios_beta_review.py`
- `ios-testflight.py`、`test_ios_testflight.py`

迁移校验：全部 112 个文件的内容与来源 tag 的 Git 对象逐一一致；未发现私钥、token、证书、签名文件或超过 500 KB 的产物。

## 阶段一限制

- 根目录 `package.json`、`pnpm-workspace.yaml`、`pnpm-lock.yaml`、`.gitattributes`、catalog 版本、`dsh-tauri`/`dsh-tauri-ui` 等 workspace 包以及桌面端壳未迁移。
- `apps/native` 依赖 `catalog:` 版本、原 monorepo 根脚本，以及 `../../config/vitest.native.config.ts`、`../../.temp` 输出目录；`app.config.js` 从仓库根读取 `THIRD_PARTY_NOTICES.md`（该文件已一并迁移以保持路径）。因此当前不能独立安装、构建、类型检查或运行 JS 测试。
- `packages/builtin-plugin-mobile-ui` 依赖 `workspace:*` 包与 `dsh-tauri` 宿主能力，当前同样不能独立构建或加载。
- 迁移的 workflows 保持原样：仍调用 `pnpm run typecheck:native`、`test:native`、`prebuild:native` 等根脚本，依赖原 lockfile，并保留 `dsh-tauri/deepseek-harness-desktop` 仓库保护条件以及由桌面 `Build & Release` 触发的逻辑；当前不能直接运行。
- 原 `ci.yml` 中的 native/mobile 检查任务属于全仓 CI，未迁移；`tests/browser-native-plugins.test.ts` 同时依赖桌面端其他插件，未迁移。

依赖抽离、独立构建与 API 适配留待后续阶段。
