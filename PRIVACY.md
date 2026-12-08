# HiCuz SOS — Privacy Policy & Support / 隐私政策与技术支持

**Effective Date / 生效日期**: 2026-12-08  
**App**: HiCuz SOS (`com.hequbing.hicuz`)  
**Support Contact / 支持联系**: hefangsheng@gmail.com  

---

## English

### 1. Data Collection: **Data Not Collected**
HiCuz SOS is a 100% offline-first iOS utility. **We do not operate a backend server for the app, do not require user accounts, do not include ads or analytics SDKs, and do not collect, sell, or transmit your personal data.**

### 2. On-Device Storage
- Your emergency contacts, chosen region, language preference, and lock screen styling are stored **exclusively on your iPhone** (`UserDefaults` & local App Group `group.com.hequbing.hicuz` to display your own Lock Screen Widget).
- Deleting the app permanently removes all stored data.

### 3. On-Demand Permissions
- **Contacts Picker**: Uses Apple's out-of-process `CNContactPickerViewController`. HiCuz SOS never requests full access to your address book and only receives the single contact you manually select.
- **Location (When In Use)**: Requested only when you tap **Locate**, **SOS SMS/Email**, or **Fill GPS Location** in the AI Prompt Builder. Coordinates stay on your device unless you explicitly send a message/email or paste the prompt into an external app.
- **Photos (Add Only)**: Requested only when you tap **Save Lock Screen Wallpaper** to export the generated PNG image into your Photos library.
- **Microphone**: Requested only when you explicitly start an SOS audio recording; audio files remain stored locally on your device.

### 4. Important Safety Disclaimer
HiCuz SOS is a personal lock-screen wallpaper, bilingual phrase, and Apple native safety navigation utility. **It is NOT an official emergency dispatch service (such as 911 / 112 / 999) and does not replace Apple's native Emergency SOS or local emergency services.** Always dial local emergency services or trigger iPhone's built-in Emergency SOS first in any life-threatening emergency.

### 5. Support & Contributions
For bug reports, questions, or contributing local overseas survival guides, email **hefangsheng@gmail.com** or open an issue in the public `hicuz-survival-skill` repository.

---

## 中文说明

### 1. 数据收集：**不收集任何用户数据**
HiCuz SOS 是一款 100% 离线优先的本地工具。**本 App 无需注册登录、无云端后端服务器、无广告、无第三方统计与追踪 SDK，绝不收集、上传或出售您的任何个人数据。**

### 2. 本机存储
- 您填写的紧急联系人、所在地区、母语与锁屏样式仅保存在您的 iPhone 本机（含本地 App Group `group.com.hequbing.hicuz`，仅用于向您自己的锁屏小组件同步数据）。
- 卸载 App 后所有数据即彻底清除。

### 3. 按需权限说明
- **通讯录选择**：采用苹果系统级隐私选择器（`CNContactPickerViewController`），App 不会请求读取您的整个通讯录，仅接收您手动点选的那一位联系人。
- **定位（使用期间）**：仅在您主动点击定位、发求助短信/邮件或一键填入 AI 位置时触发，不会在后台追踪位置。
- **相册（仅添加）**：仅在您点击「保存锁屏壁纸到相册」时写入一张壁纸图片。
- **麦克风**：仅在您手动开启求助录音时使用，录音文件保存在本机。

### 4. 安全免责声明
HiCuz SOS 为个人应急锁屏壁纸、双语求助卡与苹果原生安全指引工具，**并非官方急救调度服务（如 911 / 112 / 999），亦不替代 iPhone 系统自带的「紧急联络 SOS」**。遇危及生命情况请第一时间拨打当地急救电话或使用苹果原生紧急联络 SOS。

### 5. 技术支持与攻略投稿
如遇问题或希望补充当地海外生存攻略，请发邮件至 **hefangsheng@gmail.com**。
