# iOS 个人待办事项助手 —— Windows 侧载完整指南

> 本项目使用 Expo + React Native + TypeScript 开发，通过 EAS Build 云端编译 IPA，再用 Sideloadly + 免费 Apple ID 侧载到 iPhone。无需 Mac，无需加入 Apple Developer Program（99美元/年）。

---

## 1. 环境初始化

### 1.1 前置要求

| 工具 | 最低版本 | 检查命令 |
|------|----------|----------|
| Node.js | 18.x LTS | `node -v` |
| Git | 任意新版 | `git -v` |
| npm (随 Node 安装) | 9.x+ | `npm -v` |

**⚠️ 注意：** 以下所有命令均适配 Windows PowerShell / CMD，请勿直接复制 Linux/macOS 语法。

### 1.2 安装 Expo CLI 与 EAS CLI

在 PowerShell 中执行：

```powershell
# 安装 eas-cli（构建工具）
npm install -g eas-cli

# 验证安装
npx eas-cli --version
```

### 1.3 项目初始化（如果本仓库已包含代码，跳过此步）

如果你是从零开始新建项目：

```powershell
npx create-expo-app todo-app --template blank-typescript
cd todo-app
```

如果你已经拿到了本项目的代码（含 `package.json`、`App.tsx` 等），直接在项目根目录执行：

```powershell
npm install
```

### 1.4 安装 AsyncStorage

```powershell
npm install @react-native-async-storage/async-storage
```

---

## 2. 核心代码说明

本项目核心代码全部集中在根目录的 `App.tsx` 中，已包含以下能力：
- `SafeAreaView` — 适配 iPhone 刘海屏/灵动岛安全区
- `KeyboardAvoidingView` — 键盘弹出时自动上推输入框
- `FlatList` — 高效渲染待办列表
- `AsyncStorage` — 本地持久化，关闭 App 后数据不丢失
- 新增 / 标记完成 / 删除 三项核心功能

你不需要修改任何代码即可直接构建。如需修改 bundle identifier，请编辑 `app.json`：

```json
{
  "expo": {
    "ios": {
      "bundleIdentifier": "com.vincent.simpletodo"
    }
  }
}
```

**关键提示：** `bundleIdentifier` 必须是全局唯一的反向域名格式。建议改成你自己的标识，例如 `com.<你的昵称>.todoapp`。如果和别人重复，Sideloadly 签名时可能出现冲突。

---

## 3. EAS 云端构建配置

### 3.1 初始化 EAS 账号

```powershell
npx eas-cli login
```

如果你还没有 Expo 账号，访问 https://expo.dev/signup 免费注册一个，然后回来登录。

### 3.2 将项目与 EAS 关联

```powershell
npx eas-cli build:configure
```

执行后会提示选择平台，选择 **iOS**。这会在项目根目录生成 `.eas` 配置并关联云端项目。

### 3.3 eas.json 说明

根目录下已有 `eas.json`：

```json
{
  "cli": {
    "version": ">= 5.0.0",
    "appVersionSource": "remote"
  },
  "build": {
    "preview": {
      "ios": {
        "buildConfiguration": "Release"
      }
    }
  }
}
```

**关键说明：**
- `preview` 是 build profile 名称，对应后面的构建命令。
- 这里没有写 `"distribution": "internal"`，因为免费 Apple ID 没有 ad-hoc 分发证书，写了会导致构建失败。
- `buildConfiguration: Release` 确保生成用于真机侧载的优化包。

### 3.4 触发云端构建

```powershell
npx eas-cli build --platform ios --profile preview
```

首次构建时，EAS 会在云端拉取 macOS 编译机进行打包，免费队列通常需要 **10~30 分钟**。

构建完成后，EAS 会给你提供一个下载链接，点击下载 `.ipa` 文件到本地（例如保存到 `C:\Users\<你的用户名>\Downloads\my-todo-app.ipa`）。

**下载路径记忆：** 构建日志网页里的 "Download" 按钮，直接下载 IPA。

**⚠️ 备选方案：** 如果 EAS 提示你无法创建签名并构建失败，说明 Expo 云端策略有变动。此时可以尝试以下命令获取未签名的裸包：

```powershell
npx eas-cli build --platform ios --profile preview --local
```

但这需要本地环境支持，对 Windows 不太友好。**如果默认命令失败，请立刻检查 EAS 控制台日志，通常 free tier 用默认参数是可以成功的。**

---

## 4. Windows 侧载部署

### 4.1 下载并安装 Sideloadly

1. 访问 https://sideloadly.io/
2. 下载 Windows 版本并安装。
3. 安装完成后打开 Sideloadly。

### 4.2 配置并签名安装

**步骤：**

1. **用数据线连接 iPhone 到电脑**， unlocking iPhone（解锁屏幕）。
2. 在 Sideloadly 左上角下拉列表中，选择你的 iPhone 设备。
3. 将 EAS Build 下载的 `.ipa` 文件**拖拽**进 Sideloadly 窗口中间区域。
4. 在 Apple account 输入框中填入你的 **免费 Apple ID** 邮箱。
5. 点击 **Start** 按钮。
6. 输入 Apple ID 密码：
   - 如果你**没有开启双重认证（2FA）**，直接输入 Apple ID 密码即可。
   - 如果你**开启了双重认证**，需要前往 https://appleid.apple.com/account/manage 登录后，在「App 专用密码」处生成一个密码，然后把这个**专用密码**填进 Sideloadly。
7. 等待进度条跑完，Sideloadly 会显示 "Done!"，此时 App 已经安装到 iPhone 上。

### 4.3 信任 Apple ID 签名

安装完成后，第一次打开 App 会提示「未受信任的企业级开发者」。按以下步骤解决：

1. 打开 iPhone **设置** → **通用** → **VPN 与设备管理**（部分旧系统叫「描述文件与设备管理」）。
2. 找到以你的 Apple ID 邮箱命名的开发者条目。
3. 点击该条目，然后点击 **信任"xxx"**。
4. 返回主屏幕，再次点击 App 图标即可正常打开。

### 4.4 7 天续期操作方法

免费 Apple ID 的个人签名有效期为 **7 天**。到期后 App 会无法打开（图标变灰或闪退）。续期方法如下：

1. **不要先卸载旧 App**（优先尝试覆盖安装以保留 AsyncStorage 数据）。
2. 重新执行一次 EAS Build，或直接使用上次下载的 `.ipa`。
3. 打开 Sideloadly，按 4.2 的步骤重新签名并安装到 iPhone。
4. 安装完成后，再次到「设置 → 通用 → VPN 与设备管理」中确认信任状态。
5. **如果覆盖安装失败**，再考虑卸载旧 App 后重新安装。

**⚠️ 数据保留提示：** 待办数据保存在 App 的沙盒中。如果「卸载」App，数据会丢失。如果只是「覆盖安装」或 Sideloadly 直接重新签名安装，有很大概率数据仍然保留（但不保证 100%）。建议重要的待办定期截图备份。

### 4.5 常见报错排查

| 报错信息 | 原因 | 解决方法 |
|----------|------|----------|
| **"未受信任的企业级开发者"** | 签名后未在设置中信任 | 设置 → 通用 → VPN 与设备管理 → 信任你的 Apple ID |
| **Sideloadly 提示 "Signing failed"** | Apple ID 密码错误或 2FA 导致验证失败 | 使用 App 专用密码重新尝试；确认账号没有被锁定 |
| **"Unable to install" / "无法安装此 App"** | IPA 与设备不兼容，或 iOS 版本过低/过高 | 检查 EAS Build 日志中的 `IPHONEOS_DEPLOYMENT_TARGET`，确保不高于你 iPhone 的当前系统版本 |
| **EAS Build 因证书失败** | 免费账号无法使用 `distribution: internal` 或 ad-hoc | 确保 `eas.json` 中没有 `distribution: internal` 字段 |
| **App 打开后闪退** | 可能是 AsyncStorage 读写异常或 iOS 安全策略 | 尝试删除并重装 App（会丢失数据），或检查 `App.tsx` 中的 `JSON.parse` 是否做了异常捕获 |

---

## 5. 完整跑通清单（从 0 到在 iPhone 上增删改查）

按顺序执行以下步骤，全部打勾即代表成功：

- [ ] **步骤 1：环境检查**
  - 在 PowerShell 运行 `node -v` → 输出 `v18.x.x` 或更高
  - 运行 `npm -v` → 输出 `9.x.x` 或更高

- [ ] **步骤 2：安装依赖**
  - 在项目根目录运行 `npm install`
  - 运行 `npm install -g eas-cli`
  - 运行 `npx eas-cli login` → 登录成功

- [ ] **步骤 3：配置项目**
  - 确认 `app.json` 中的 `ios.bundleIdentifier` 已改成你自己的唯一标识
  - 运行 `npx eas-cli build:configure` → 选择 iOS

- [ ] **步骤 4：云端构建**
  - 运行 `npx eas-cli build --platform ios --profile preview`
  - 等待构建完成，下载 `.ipa` 文件到本地

- [ ] **步骤 5：Sideloadly 侧载**
  - 打开 Sideloadly，连接 iPhone
  - 拖入 `.ipa`，输入 Apple ID，点击 Start 安装
  - iPhone 上前往「设置 → 通用 → VPN 与设备管理」信任开发者

- [ ] **步骤 6：功能验证**
  - 打开 iPhone 上的 App
  - 在输入框输入一条待办，点击「添加」→ 列表中显示该条待办
  - 点击待办文字 → 文字出现删除线（标记完成）
  - 再次点击 → 删除线消失（取消完成）
  - 点击「删除」按钮 → 该条待办从列表中移除
  - 划掉 App（从后台关闭），重新打开 → 待办数据仍然存在

**恭喜你，全部完成！**
