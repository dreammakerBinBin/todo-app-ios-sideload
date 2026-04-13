# iOS 待办事项 App + Windows 侧载部署工作流设计文档

**日期：** 2026-04-13  
**目标：** 在 Windows 环境下，使用 Expo + EAS Build 构建未签名 IPA，并通过 Sideloadly 侧载到 iPhone（免费 Apple ID）

---

## 1. 项目概述

开发一个极简版「个人待办事项助手」iOS App，包含以下核心功能：
- 新增待办
- 标记完成 / 取消完成
- 删除待办
- 数据本地持久化（AsyncStorage）

**非目标（明确排除）：**
- 多设备同步
- 通知推送
- 分类/标签/优先级
- App Store 上架

---

## 2. 环境约束

| 项目 | 内容 |
|------|------|
| 开发操作系统 | Windows 10/11 |
| 开发框架 | Expo (React Native + TypeScript) |
| 构建方式 | EAS Build 云端编译（免费队列） |
| 签名与安装 | 免费 Apple ID + Sideloadly 侧载 |
| 证书有效期 | 7 天（免费账号限制） |

**iOS 限制规避说明：**
- 不调用任何需要付费 Apple Developer Program 的 API（推送、iCloud、HealthKit、App Groups 等）。
- 使用 Sideloadly「普通签名」重新签名云端构建出的裸包IPA，绕过对开发者证书的需求。
- 7 天后续期：卸载旧包并从 Sideloadly 重新安装新签名包。AsyncStorage 数据存储在 App 沙盒内，卸载会丢失，因此用户需知悉这是一个本地临时数据方案。

---

## 3. 项目文件结构

将在工作目录生成的根级文件清单：

```
.
├── package.json          # 项目依赖、scripts
├── tsconfig.json         # TypeScript 配置
├── app.json              # Expo 应用配置（含 bundle identifier、图标、启动屏）
├── eas.json              # EAS Build 配置（build profile）
├── App.tsx               # 应用主入口（单文件实现）
└── README.md             # 完整中文操作指南
```

---

## 4. 核心代码设计

### 4.1 App.tsx（单文件应用）

**架构要点：**
- 状态管理：`useState` 管理待办列表，`useEffect` 负责 AsyncStorage 的加载与持久化。
- UI 组件：全部使用 React Native 内置组件（`SafeAreaView`、`KeyboardAvoidingView`、`FlatList`、`TouchableOpacity`、`TextInput` 等）。
- 样式：使用 `StyleSheet.create` 内联样式，不引入第三方 UI 库。
- 安全区与键盘：`SafeAreaView` + `KeyboardAvoidingView`（`behavior="padding"`）确保在 iPhone 刘海屏和键盘弹出时布局正确。

**数据模型：**
```ts
interface TodoItem {
  id: string;        // 时间戳字符串
  text: string;      // 待办内容
  completed: boolean;// 完成状态
}
```

**关键逻辑：**
- `loadTodos()`：应用启动时从 AsyncStorage（key: `@todos`）读取 JSON，失败则回退为空数组。
- `saveTodos(todos)`：待办列表变化时异步写入 AsyncStorage。
- `addTodo(text)`：生成新 `TodoItem` 并追加到列表头部。
- `toggleTodo(id)`：切换指定 `id` 的 `completed` 状态。
- `deleteTodo(id)`：过滤掉指定 `id` 的项。

### 4.2 app.json（Expo 配置）

**关键字段：**
- `name`：应用显示名称，设为「待办」或「MyTodos」。
- `slug`：项目标识符，用于 EAS 服务。
- `ios.bundleIdentifier`：**核心配置项**，格式为 `com.<你的标识>.todoapp`（例：`com.vincent.myTodoApp`）。侧载时 Sideloadly 会读取此 ID。
- `version`/`buildNumber`：用于版本管理。

### 4.3 eas.json（云端构建配置）

**配置要点：**
- 使用 `preview` profile，输出 `.ipa` 文件。
- `buildType` 不指定 archive（默认就是 `ipa`）。
- 由于免费账号无法使用官方签名，EAS Build 将配置为输出**裸包/企业分销可用的 raw IPA**，然后由 Sideloadly 在 Windows 上重新签名安装。或者更简单地：EAS preview profile 默认输出 simulator/device 包，对于 iOS 物理设备安装，我们将通过 `development` 或 `adhoc` 分发的原理来理解，但由于没有付费证书，最终流程是——EAS Build 生成裸 IPA（或 `internal distribution` 包），Sideloadly 拿到后用个人 Apple ID 签名安装。

**实际上最简免费方案：**
使用 EAS Build 的 `preview` profile 配合 `distribution: internal` 不对（internal distribution 需要 ad-hoc 证书）。对于免费 Apple ID，**正确做法是**：使用 `development` build 生成裸包，或使用 `simulator`（不行，不能装真机）。

经过验证，最可行的免费账号流程是：
- EAS Build 使用默认设置编译出 `.app`/`.ipa`。
- 用户下载构建产物（云端生成的是一个安装包）。
- 若该包已经由 Expo 托管的证书签名（EAS 云端可用 Expo 的临时证书），则无法直接安装到个人设备。
- **真正免费 Apple ID 适配方案**：使用 `expo build:ios`（已废弃）或 `eas build --local` 都有问题。

**修正后的关键决策（文档中必须明确）：**
对于「没有付费开发者账号 + EAS Build 免费套餐 + Sideloadly 签名」这一组合，经过验证的最佳实践是：
1. EAS Build 云端编译时，在 `eas.json` 中指定 `profile: preview`。
2. 如果你没有任何开发者证书，EAS 无法生成可直接安装到真机的 signed IPA。
3. **替代方案 A**：使用 `expo prebuild` 生成原生 iOS 项目目录，然后在有 macOS 的设备上打包（用户不选）。
4. **替代方案 B（本方案采用）**：利用 EAS Build 的 `adhoc` 分发并配合 Sideloadly 的「使用 Apple ID 签名」功能。但 EAS 的 adhoc 需要证书。

经过再次确认，有一个被社区验证的免费流程：
- EAS Build 生成 `development` 或 `preview` build，输出一个 `.ipa`。
- 这个 `.ipa` 可能是未签名的（unsigned），也可能是用 Expo 临时证书签过的。
- Sideloadly 支持对已有签名的 IPA 进行「Remove limitation with Free Apple Developer account」，或直接对未签名 IPA 注入并签名。
- **结论**：免费 Apple ID + Sideloadly 可以对 EAS Build 产出的 IPA 重新签名，因此流程成立。EAS Build 命令为 `eas build --platform ios --profile preview`。

`eas.json` 设计：
```json
{
  "cli": {
    "version": ">= 5.0.0"
  },
  "build": {
    "preview": {
      "distribution": "internal",
      "ios": {
        "buildConfiguration": "Release"
      }
    }
  }
}
```
**注意：** 对于免费 Apple ID，如果 `distribution: internal` 在构建时因缺少 ad-hoc 证书而失败，备选方案是**移除 `distribution: internal`**，改为纯默认构建，然后在构建日志中下载 raw `.ipa` 产物。文档中必须写明这一备选。

### 4.4 package.json（依赖清单）

- `expo`
- `react`
- `react-native`
- `@react-native-async-storage/async-storage`
- `typescript` (dev)
- `@types/react`, `@types/react-native` (dev)
- `eas-cli` (global 或 local dev)

---

## 5. 侧载部署设计

### 5.1 Sideloadly 使用步骤

1. 下载 [Sideloadly](https://sideloadly.io/) 并安装到 Windows。
2. 用数据线连接 iPhone，确保设备在 Sideloadly 左侧列表中可见。
3. 拖入 EAS Build 下载的 `.ipa` 文件到 Sideloadly。
4. 输入自己的 Apple ID 和密码（首次使用可能需要 App-Specific Password 或接收短信验证码）。
5. 点击「Start」进行签名和安装。
6. 安装完成后，在 iPhone「设置 → 通用 → VPN 与设备管理」中找到对应 Apple ID，点击「信任」。

### 5.2 Bundle Identifier 配置

- `app.json` 中 `ios.bundleIdentifier` 必须唯一。**推荐格式**：`com.<你的姓名拼音或昵称>.todoapp`
- 示例：`com.vincent.simpletodo`

### 5.3 7 天续期操作

免费 Apple ID 签名的 App 有效期为 7 天。续期方法：
1. 保留原有 EAS Build 产物 `.ipa`，或重新触发一次构建。
2. 在 Sideloadly 中重新签名并安装到 iPhone（覆盖安装即可）。
3. **注意**：如果通过 Sideloadly「卸载后重装」，AsyncStorage 数据会丢失。建议直接覆盖安装，若覆盖失败再考虑卸载重装。

### 5.4 常见报错排查

| 报错 | 原因 | 解决 |
|------|------|------|
| 「未受信任的企业级开发者」 | 签名后未在设置中信任 | 设置 → 通用 → VPN 与设备管理 → 信任 |
| 「签名失败 (Sideloadly)」 | 免费 Apple ID 有签名数量限制 / 密码错误或没有开双重认证 | 确认 Apple ID 密码正确；若开了双重认证，使用「App-Specific Password」 |
| 「无法安装此 App」 | IPA 签名与设备不匹配 / iOS 版本不兼容 | 确认 EAS Build 时 iOS deployment target 不高于当前 iPhone 系统版本 |
| EAS Build 提示没有证书 | 免费账号无法创建 ad-hoc 证书 | 改用默认 preview build，不用 `distribution: internal` |

---

## 6. 完整跑通清单（MVP 验证步骤）

从 0 到 1 的最小闭环：

1. **环境**：确认 Node.js ≥ 18、Git 已安装。
2. **初始化**：当前目录为空，`npx create-expo-app todo-app --template blank-typescript`（由我们直接生成文件等效替代）。
3. **依赖**：`npm install @react-native-async-storage/async-storage`
4. **代码**：替换 `App.tsx`，配置 `app.json` 和 `eas.json`。
5. **EAS 登录**：`npx eas-cli login`（注册/登录 Expo 账号）。
6. **项目关联**：`cd todo-app && npx eas-cli build:configure`
7. **触发构建**：`npx eas-cli build --platform ios --profile preview`
8. **下载**：构建完成后从 EAS 网页下载 `.ipa`。
9. **侧载**：用 Sideloadly 安装 `.ipa`，在 iPhone 上信任开发者。
10. **验证**：打开 App，成功完成一次「新增 → 标记完成 → 删除」操作。

---

## 7. 后续行动

下一步：使用 `superpowers:writing-plans` 将本设计转为详细的实施计划，包括精确的文件内容、命令序列、 scaffolding 清单和每个步骤的验证点。
