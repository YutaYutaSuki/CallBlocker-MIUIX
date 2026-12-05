<div align="center">

# 🛡️ 电话拦截 · CallBlocker

### 💎 液态玻璃 × Miuix ｜ 把骚扰电话挡在玻璃外面 💎

![Version](https://img.shields.io/badge/version-0.0.4-3482FF?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-13%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![UI](https://img.shields.io/badge/UI-Miuix%20%2B%20Liquid%20Glass-FF6FA5?style=for-the-badge)
![License](https://img.shields.io/badge/License-GPL--3.0-FFB547?style=for-the-badge)

**📴 完全离线　·　🚫 无广告　·　🔓 无需 Root　·　🍃 无需 GMS**

</div>

---

## ✨ 功能亮点

| | 功能 | 说明 |
|:-:|---|---|
| 🔢 | **号码开头拦截** | 一条规则挡住整个号段 |
| 🎯 | **完整号码拦截** | 指哪打哪 |
| 🗺️ | **归属地拦截** | 按中国大陆省 / 市拦截，支持手机号和固话区号 |
| ⚫⚪ | **黑白名单** | 白名单优先级最高 |
| 🔕 | **拦截所有来电** | 只有白名单能打进来 |
| 👤 | **拦截陌生来电** | 不在通讯录的号码统统拦下 |
| 👻 | **拦截隐藏号码** | 不显示号码？不接 |
| 🤫 | **仅静音模式** | 不挂断，只是安静 |
| 📜 | **拦截记录** | 每一次拦截都写明原因 |
| 📦 | **导入导出** | 规则和外观配置一键备份 |

## 🎨 颜值担当

- 🧊 **液态玻璃**：卡片与悬浮底栏，折射、模糊、浓度、圆角随你调
- 🌈 **Miuix 主题**：浅色 / 深色 / Monet，多种主题色与配色风格
- 🖼️ **自定义背景**：纯色、彩色光斑，或者换上你喜欢的图片

## ⚖️ 拦截优先级

```text
⚪ 白名单（放行）
   ⬇
🔕 拦截所有来电
   ⬇
👤 联系人放行 / 陌生来电拦截
   ⬇
⚫ 黑名单
   ⬇
✅ 正常响铃
```

> 隐藏号码没有可匹配的内容，由对应的开关单独判断。总开关关闭时不拦截任何来电。

## 🚀 快速上手

1. 📲 安装 APK 并打开应用
2. 🔑 点击授权，设为「来电识别与骚扰拦截」应用
3. 📇 按需授予通讯录和通知权限
4. ➕ 添加你的第一条规则
5. 😌 享受清静

> 🧰 使用 Thanox、Freezer 或国产系统的后台管理时，请把本应用加入白名单，仅在AOSP上测试通过，其他国内OS未知。

## 🏗️ 云端编译

1. 📤 将 `CallBlocker.zip` 上传到仓库根目录
2. 📝 确认工作流位于 `.github/workflows/build.yml`
3. ▶️ 打开 **Actions**，手动 **Run workflow**
4. 📥 在 **Artifacts** 中下载 APK

> ⚠️ CI 使用临时 debug 签名，覆盖安装可能失败。卸载前请先导出配置。

## 🧬 技术栈

`Kotlin` · `Jetpack Compose` · `Miuix 0.9.5-rc04` · `CallScreeningService`

## 🔐 权限说明

| 权限 | 用途 |
|---|---|
| 📇 读取通讯录 | 识别联系人与陌生来电 |
| 🔔 发送通知 | 拦截提醒 |

应用没有声明联网权限。

## 📚 数据与许可

归属地数据来自 [xluohome/phonedata](https://github.com/xluohome/phonedata)（数据更新于 2023-02），新号段可能无法识别，携号转网号码按原号段判断。

本项目以 **MIT license** 发布。

---

<div align="center">

### ⭐ 如果它帮你挡下了一通骚扰电话，点个 Star 吧 ⭐

</div>
