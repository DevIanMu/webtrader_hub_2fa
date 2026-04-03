# 2FA (Two-Factor Authentication) 模块产品需求文档

## 1. 概述

### 1.1 功能定位
为用户提供双因素认证功能，增强账户安全性。支持SMS短信验证和Email邮箱验证两种方式。

### 1.2 核心原则
- **互斥性**：用户只能同时使用一种2FA方式
- **前置验证**：开启2FA前必须确保对应的手机号/邮箱已验证
- **平滑切换**：支持从一种2FA方式切换到另一种，切换时自动关闭原方式

---

## 2. 状态定义

### 2.1 2FA状态
| 状态 | 说明 |
|------|------|
| Disabled | 2FA未启用，显示黄色"Disabled"标签 |
| Enabled | 2FA已启用，显示绿色"Enabled"标签 |

### 2.2 验证方式状态
| 方式 | 依赖验证项 |
|------|-----------|
| SMS 2FA | 手机号验证状态 |
| Email 2FA | 邮箱验证状态 |

### 2.3 手机号/邮箱验证状态
| 状态 | UI表现 | 操作按钮 |
|------|--------|---------|
| Unverified | 显示"Unverified"灰色文字 | 蓝色"Verify"按钮 |
| Verified | 显示脱敏后的号码/邮箱，绿色文字 | 白色"Change"按钮 |

---

## 3. 交互流程

### 3.1 开启2FA（首次启用）

#### 场景A：对应手机号/邮箱已验证
```
用户点击SMS/Email开关
    ↓
弹出【确认弹窗】
    ↓
用户点击"Confirm"
    ↓
开启2FA成功
显示Toast："SMS/Email Authentication has been enabled"
```

**确认弹窗文案：**
- SMS：`You will be using the following phone number for 2FA *****8888`
- Email：`You will be using the following email address for 2FA *****rsw@xxhi.cc`

#### 场景B：对应手机号/邮箱未验证
```
用户点击SMS/Email开关
    ↓
弹出【验证弹窗】
    ↓
用户填写手机号/邮箱 + 验证码
    ↓
用户点击"Confirm"
    ↓
完成手机号/邮箱验证
开启2FA成功
显示Toast："Phone number/Email verified successfully"
显示Toast："SMS/Email Authentication has been enabled"
```

**验证弹窗文案：**
- SMS：`Verify your phone number before enabling 2FA`
- Email：`Verify your email address before enabling 2FA`

**验证弹窗字段：**
- 手机号/邮箱输入框
- 验证码输入框
- 发送验证码按钮（60秒倒计时）

---

### 3.2 关闭2FA

```
用户点击已启用的SMS/Email开关
    ↓
弹出【关闭确认弹窗】（需要验证码）
    ↓
用户输入验证码，点击"Disable"
    ↓
关闭2FA成功
显示Toast："SMS/Email Authentication has been disabled"
```

**关闭弹窗文案：**
- SMS：`Enter the verification code sent to your phone to disable 2FA. This will make your account less secure.`
- Email：`Enter the verification code sent to your email to disable 2FA. This will make your account less secure.`

---

### 3.3 切换2FA方式（已开启A方式，想切换到B方式）

#### 场景A：B方式对应的手机号/邮箱已验证
```
用户点击另一种2FA开关
    ↓
弹出【确认弹窗（带切换警告）】
    ↓
用户点击"Confirm"
    ↓
关闭原2FA方式
开启新2FA方式
显示Toast："SMS/Email Authentication has been enabled"
显示Toast："SMS/Email Authentication has been disabled"（前一个方式）
```

**确认弹窗文案（带警告）：**
```
You will be using the following phone number for 2FA *****8888

⚠️ Enabling this will disable your current Email 2FA.
```

#### 场景B：B方式对应的手机号/邮箱未验证
```
用户点击另一种2FA开关
    ↓
弹出【验证弹窗（带切换警告）】
    ↓
用户填写手机号/邮箱 + 验证码
    ↓
用户点击"Confirm"
    ↓
完成手机号/邮箱验证
关闭原2FA方式
开启新2FA方式
显示Toast："Phone number/Email verified successfully"
显示Toast："SMS/Email Authentication has been enabled"
显示Toast："SMS/Email Authentication has been disabled"（前一个方式）
```

**验证弹窗文案（带警告）：**
```
Verify your phone number before enabling 2FA

⚠️ Enabling this will disable your current Email 2FA.
```

---

## 4. UI组件规范

### 4.1 确认弹窗（Confirm Modal）
- 图标：🔐
- 标题：Enable Two-Factor Authentication
- 主文案：根据方式显示对应文案
- 警告文案（切换时）：红色字体，⚠️ 前缀
- 按钮：Cancel（灰色）、Confirm（蓝色）

### 4.2 验证弹窗（Verify First Modal）
- 图标：🔐
- 标题：Enable Two-Factor Authentication
- 描述文案：提示需要先验证
- 警告文案（切换时）：红色字体，⚠️ 前缀
- 输入项：
  - 手机号/邮箱输入框
  - 验证码输入框 + 发送按钮
- 按钮：Cancel（灰色）、Confirm（蓝色）

### 4.3 关闭弹窗（Disable Modal）
- 图标：⚠️
- 标题：Disable Two-Factor Authentication?
- 描述文案：提示需要验证码及安全风险
- 输入项：验证码输入框 + 发送按钮
- 按钮：Cancel（灰色）、Disable（红色）

### 4.4 Toast提示
- 位置：页面顶部居中
- 样式：白色背景，绿色左边框，✓图标
- 自动消失：3秒
- 支持手动关闭

---

## 5. 文案规范

### 5.1 成功提示文案
| 场景 | 文案 |
|------|------|
| SMS 2FA开启 | SMS Authentication has been enabled |
| Email 2FA开启 | Email Authentication has been enabled |
| SMS 2FA关闭 | SMS Authentication has been disabled |
| Email 2FA关闭 | Email Authentication has been disabled |
| 手机号验证成功 | Phone number verified successfully |
| 邮箱验证成功 | Email verified successfully |

### 5.2 警告文案
| 场景 | 文案 |
|------|------|
| 切换到SMS（原Email） | ⚠️ Enabling this will disable your current Email 2FA. |
| 切换到Email（原SMS） | ⚠️ Enabling this will disable your current SMS 2FA. |

---

## 6. 数据结构

### 6.1 State定义
```javascript
// 2FA状态
let twoFAState = {
    enabled: boolean,    // 是否启用
    method: string|null  // 'sms' | 'email' | null
};

// 验证状态
let verificationState = {
    email: boolean,   // 邮箱是否已验证
    phone: boolean    // 手机号是否已验证
};
```

### 6.2 本地存储
- 手机号脱敏显示：`*****8888`
- 邮箱脱敏显示：`*****rsw@xxhi.cc`

---

## 7. 异常处理

### 7.1 验证码未填写
- 点击Confirm时校验
- 提示：`Please fill in all fields`

### 7.2 验证码发送冷却
- 发送按钮显示倒计时（60s）
- 冷却期间按钮禁用

---

## 8. 待确认事项

1. **验证码有效期**：当前 demo 未实现实际验证码校验，真实场景需定义验证码有效期（如5分钟）
2. **手机号/邮箱格式校验**：当前 demo 未做格式校验，真实场景需添加正则校验
3. **后端接口**：需对接实际的验证码发送和校验接口
4. **切换确认**：当前设计在弹窗中提示切换警告，是否需要二次确认弹窗？
