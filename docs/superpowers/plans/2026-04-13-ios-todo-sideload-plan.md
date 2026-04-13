# iOS 待办 App + Windows 侧载部署工作流实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 Windows 环境下搭建一个极简 Expo 待办 App 项目，配置 EAS Build 云端编译，输出可侧载的 IPA，并配备完整中文操作指南。

**Architecture:** 单文件 React Native 应用（App.tsx），内置状态管理 + AsyncStorage 持久化，通过 EAS 免费队列构建 iOS Release 包，最终使用 Sideloadly + 免费 Apple ID 签名安装到 iPhone。

**Tech Stack:** Expo SDK 50, React Native, TypeScript, AsyncStorage, EAS CLI, Sideloadly

---

## 文件结构

| 文件 | 责任 |
|------|------|
| `package.json` | 定义项目依赖（expo, react-native, async-storage, typescript 等）和 npm scripts |
| `tsconfig.json` | TypeScript 编译器配置 |
| `app.json` | Expo 全局配置，包含应用名称、slug、iOS bundleIdentifier |
| `eas.json` | EAS Build 配置，定义 preview build profile |
| `App.tsx` | 应用主入口，包含待办增删改查完整 UI 和 AsyncStorage 逻辑 |
| `README.md` | 面向用户的完整中文操作指南，覆盖环境初始化到侧载验证全流程 |

---

## 前置检查

当前目录 `C:\D\develop_project\apple_app\todo_app` 已初始化 git，但为空目录（仅含 `docs/superpowers/specs/` 下的设计文档）。所有应用代码文件将直接在仓库根目录创建。

---

## Task 1: 创建 package.json

**Files:**
- Create: `package.json`

- [ ] **Step 1: 写入 package.json**

```json
{
  "name": "my-todo-app",
  "version": "1.0.0",
  "main": "node_modules/expo/AppEntry.js",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web"
  },
  "dependencies": {
    "expo": "~50.0.0",
    "react": "18.2.0",
    "react-native": "0.73.0",
    "@react-native-async-storage/async-storage": "1.21.0"
  },
  "devDependencies": {
    "@babel/core": "^7.20.0",
    "@types/react": "~18.2.45",
    "typescript": "^5.3.0"
  },
  "private": true
}
```

- [ ] **Step 2: Commit package.json**

```bash
git add package.json
git commit -m "chore: add package.json with expo, react-native, async-storage deps"
```

---

## Task 2: 创建 tsconfig.json

**Files:**
- Create: `tsconfig.json`

- [ ] **Step 1: 写入 tsconfig.json**

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true
  }
}
```

- [ ] **Step 2: Commit tsconfig.json**

```bash
git add tsconfig.json
git commit -m "chore: add tsconfig.json"
```

---

## Task 3: 创建 app.json（Expo 应用配置）

**Files:**
- Create: `app.json`

- [ ] **Step 1: 写入 app.json**

```json
{
  "expo": {
    "name": "MyTodoApp",
    "slug": "my-todo-app",
    "version": "1.0.0",
    "orientation": "portrait",
    "userInterfaceStyle": "light",
    "assetBundlePatterns": [
      "**/*"
    ],
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.vincent.simpletodo"
    }
  }
}
```

**关键配置说明：**
- `ios.bundleIdentifier` 使用了示例值 `com.vincent.simpletodo`。侧载前，用户**必须**将其替换为自己的唯一标识（如 `com.yourname.todoapp`）。若与他人冲突可能导致 Sideloadly 签名异常。

- [ ] **Step 2: Commit app.json**

```bash
git add app.json
git commit -m "chore: add app.json with ios bundleIdentifier"
```

---

## Task 4: 创建 eas.json（EAS Build 配置）

**Files:**
- Create: `eas.json`

- [ ] **Step 1: 写入 eas.json**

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

**关键配置说明：**
- 未设置 `distribution: internal`，避免免费 Apple ID 因缺少 ad-hoc 证书导致构建失败。
- `buildConfiguration: Release` 确保生成生产优化的 App 包。
- EAS CLI 版本要求 `>= 5.0.0`。

- [ ] **Step 2: Commit eas.json**

```bash
git add eas.json
git commit -m "chore: add eas.json with preview build profile for ios release"
```

---

## Task 5: 创建 App.tsx（核心应用代码）

**Files:**
- Create: `App.tsx`

- [ ] **Step 1: 写入 App.tsx**

```tsx
import React, { useState, useEffect } from 'react';
import {
  SafeAreaView,
  StyleSheet,
  Text,
  TextInput,
  TouchableOpacity,
  FlatList,
  View,
  KeyboardAvoidingView,
  Platform,
  StatusBar,
} from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

// 待办项数据模型
interface TodoItem {
  id: string;
  text: string;
  completed: boolean;
}

// AsyncStorage 中使用的键名
const STORAGE_KEY = '@todos';

export default function App() {
  const [todos, setTodos] = useState<TodoItem[]>([]);
  const [inputText, setInputText] = useState('');

  // 应用启动时从 AsyncStorage 加载数据
  useEffect(() => {
    const loadTodos = async () => {
      try {
        const json = await AsyncStorage.getItem(STORAGE_KEY);
        if (json) {
          setTodos(JSON.parse(json));
        }
      } catch (e) {
        console.error('Failed to load todos from storage', e);
      }
    };
    loadTodos();
  }, []);

  // 待办列表变化时保存到 AsyncStorage
  useEffect(() => {
    const saveTodos = async () => {
      try {
        await AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
      } catch (e) {
        console.error('Failed to save todos to storage', e);
      }
    };
    saveTodos();
  }, [todos]);

  // 新增待办
  const addTodo = () => {
    const text = inputText.trim();
    if (!text) return;
    const newTodo: TodoItem = {
      id: Date.now().toString(),
      text,
      completed: false,
    };
    setTodos([newTodo, ...todos]);
    setInputText('');
  };

  // 切换完成状态
  const toggleTodo = (id: string) => {
    setTodos(
      todos.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  // 删除待办
  const deleteTodo = (id: string) => {
    setTodos(todos.filter((todo) => todo.id !== id));
  };

  // 渲染单个待办项
  const renderItem = ({ item }: { item: TodoItem }) => (
    <View style={styles.todoItem}>
      <TouchableOpacity onPress={() => toggleTodo(item.id)} style={styles.todoTextContainer}>
        <Text style={[styles.todoText, item.completed && styles.completedText]}>
          {item.text}
        </Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={() => deleteTodo(item.id)} style={styles.deleteButton}>
        <Text style={styles.deleteButtonText}>删除</Text>
      </TouchableOpacity>
    </View>
  );

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="dark-content" />
      <Text style={styles.header}>待办事项</Text>

      <KeyboardAvoidingView
        behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        style={styles.keyboardAvoider}
      >
        <FlatList
          data={todos}
          keyExtractor={(item) => item.id}
          renderItem={renderItem}
          contentContainerStyle={styles.listContent}
          ListEmptyComponent={
            <Text style={styles.emptyText}>暂无待办，添加一条吧！</Text>
          }
        />

        <View style={styles.inputContainer}>
          <TextInput
            style={styles.input}
            placeholder="输入新的待办..."
            value={inputText}
            onChangeText={setInputText}
            onSubmitEditing={addTodo}
            returnKeyType="done"
          />
          <TouchableOpacity onPress={addTodo} style={styles.addButton}>
            <Text style={styles.addButtonText}>添加</Text>
          </TouchableOpacity>
        </View>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  header: {
    fontSize: 28,
    fontWeight: 'bold',
    textAlign: 'center',
    marginVertical: 16,
  },
  keyboardAvoider: {
    flex: 1,
  },
  listContent: {
    paddingHorizontal: 16,
    paddingBottom: 8,
  },
  emptyText: {
    textAlign: 'center',
    marginTop: 40,
    color: '#999',
    fontSize: 16,
  },
  todoItem: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: 12,
    borderBottomWidth: 1,
    borderBottomColor: '#eee',
  },
  todoTextContainer: {
    flex: 1,
  },
  todoText: {
    fontSize: 16,
    color: '#333',
  },
  completedText: {
    textDecorationLine: 'line-through',
    color: '#aaa',
  },
  deleteButton: {
    backgroundColor: '#ff4d4f',
    paddingHorizontal: 12,
    paddingVertical: 6,
    borderRadius: 4,
    marginLeft: 8,
  },
  deleteButtonText: {
    color: '#fff',
    fontSize: 14,
  },
  inputContainer: {
    flexDirection: 'row',
    padding: 12,
    borderTopWidth: 1,
    borderTopColor: '#eee',
    backgroundColor: '#fafafa',
  },
  input: {
    flex: 1,
    height: 44,
    borderWidth: 1,
    borderColor: '#ccc',
    borderRadius: 6,
    paddingHorizontal: 12,
    backgroundColor: '#fff',
    fontSize: 16,
  },
  addButton: {
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#1890ff',
    paddingHorizontal: 18,
    borderRadius: 6,
    marginLeft: 8,
  },
  addButtonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: 'bold',
  },
});
```

- [ ] **Step 2: Commit App.tsx**

```bash
git add App.tsx
git commit -m "feat: add todo app with add, toggle, delete and asyncstorage persistence"
```

---

## Task 6: 创建 README.md（完整中文操作指南）

**Files:**
- Create: `README.md`

- [ ] **Step 1: 写入 README.md**

```markdown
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

构建完成后，EAS 会给你提供一个下载链接，点击下载 `.ipa` 文件到本地（例如保存到 `C:\Users\<你的用户名\u003e\Downloads\my-todo-app.ipa`）。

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
```

- [ ] **Step 2: Commit README.md**

```bash
git add README.md
git commit -m "docs: add complete Chinese guide for iOS sideloading from Windows"
```

---

## Task 7: 可选 — 推送初始项目到远端 GitHub

**Files:**
- 无新文件，仅 git remote 操作

- [ ] **Step 1: 初始化并推送（用户可自行执行）**

用户提到他的本地可以推送远端 GitHub。这一步仅作为说明写在计划中，不强制由 agent 执行（因为需要用户自己的 GitHub repo URL）：

```bash
# 用户替换为自己的仓库地址
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

---

## 自我审查（Self-Review）

### 1. Spec Coverage
- ✅ 环境初始化 → README.md 第 1 节
- ✅ 核心代码（App.tsx）→ Task 5
- ✅ EAS 云端构建配置（eas.json + package.json）→ Task 1 + Task 4 + README.md 第 3 节
- ✅ Windows 侧载部署 → README.md 第 4 节
- ✅ 跑通清单 → README.md 第 5 节
- ✅ Bundle Identifier 说明 → Task 3 注释 + README.md
- ✅ 7 天续期说明 → README.md 4.4
- ✅ 常见报错排查 → README.md 4.5

### 2. Placeholder Scan
- ✅ 无 "TBD"、"TODO"、"implement later"、"fill in details"
- ✅ 每个代码步骤均提供了完整可复制的代码块
- ✅ 无类似 "Add appropriate error handling" 的模糊描述

### 3. Type Consistency
- ✅ `TodoItem` 接口在 Task 5 统一定义为 `{ id: string; text: string; completed: boolean; }`
- ✅ `STORAGE_KEY` 常量统一为 `'@todos'`
- ✅ `bundleIdentifier` 在 `app.json` 中统一使用 `com.vincent.simpletodo`，README 中也进行了说明和提醒

---

## 执行方式

Plan complete and saved to `docs/superpowers/plans/2026-04-13-ios-todo-sideload-plan.md`.

**Two execution options:**

1. **Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration
2. **Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

Which approach?
