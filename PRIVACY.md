# HiCuz SOS — Privacy Policy & Support / 隐私政策与技术支持

**Effective Date / 生效日期**: 2026-12-08  
**App**: HiCuz SOS (`com.hequbing.hicuzsos`)  
**Support Contact / 支持联系**: hefangsheng@gmail.com  

---

## English

### 1. Data Collection: **Data Not Collected**
HiCuz SOS is a 100% offline-first iOS utility. **We do not operate a backend server for the app, do not require user accounts, do not include ads or analytics SDKs, and do not collect, sell, or transmit your personal data.**

### 2. On-Device Storage
- Your emergency contacts, chosen region, language preference, lock screen styling, and daily QR label are stored **exclusively on your iPhone** (`UserDefaults`).
- AI survival packs you import are stored as local JSON files in the app's Documents directory. They are never uploaded. Note: iOS may include standard Documents files in your personal iCloud / Finder device backup unless excluded; SOS audio recordings and the saved daily QR image are explicitly marked excluded from backups.
- Deleting the app removes this app-owned data. It does **not** remove photos you exported to the Photos library, or copies you already sent through the share sheet / Messages / Mail — those live in Apple's Photos app or with the recipient.

### 2.1 Photos — system picker only
- Choosing a custom lock-screen background or a daily QR image uses Apple's **system Photos picker**. The app receives only the single image you select, not your library.
- A custom background photo is held **in memory only** for the active preview session and is written to Photos only when you tap Save Lock Screen Wallpaper. A daily QR image is copied into the app's own container (excluded from backups) so it stays available for future exports until you remove it.

### 2.2 Location, caching and Apple reverse geocoding
- Location is requested only when you tap **Locate**, **SOS SMS/Email**, **Copy SOS Text**, or **Fill GPS Location**. There is no background tracking.
- To turn coordinates into a readable address, the app asks Apple's `CLGeocoder` for reverse geocoding. That exchanges the coordinate with Apple under Apple's privacy terms; it is not sent to the developer.
- The most recent fix is cached locally (with its timestamp) for up to **6 hours** so an SOS text still carries an approximate position when there is no signal; expired fixes (> 6 hours) are not embedded. You can clear both the in-memory and cached fix in the app, and uninstalling removes it.

### 2.3 Emergency audio recordings
- Recording starts only when you explicitly tap Record, and continues while the app holds the audio session (a call, lock screen, or another app taking the microphone can interrupt it).
- Clips are saved **locally** in the app's Documents directory. They are shared only when you tap Share; nothing is uploaded automatically.
- A small crash journal may be kept next to a clip so the app can label a clip that was interrupted by a crash.

### 2.4 Clipboard and sharing
- "Copy" actions and the share sheet run only on your tap. What happens next is controlled by the destination app or service you choose (Messages, Mail, another installed app, clipboard managers, etc.).

### 2.5 In-App Purchase (StoreKit 2)
- The only purchase is an optional **one-time non-consumable** ("Supporter Edition Skins"). Apple processes the transaction; the app receives StoreKit's signed transaction/entitlement and stores a local unlock flag. The developer does not receive your name, payment details, or Apple Account.
- Refunds and revocations are reflected by re-checking StoreKit; no purchase data is collected by the developer.

### 3. On-Demand Permissions
- **Contacts Picker**: Uses Apple's out-of-process `CNContactPickerViewController`. HiCuz SOS never requests full access to your address book and only receives the single contact you manually select.
- **Location (When In Use)**: Requested only when you tap **Locate**, **SOS SMS/Email**, **Copy SOS Text**, or **Fill GPS Location** in the AI Prompt Builder. To turn coordinates into a readable street address, iOS passes them to Apple's `CLGeocoder` under Apple's privacy terms; coordinates are never sent to the developer and are shared elsewhere only when you explicitly send a message/email or paste copied text.
- **Photos — system picker (read one image)**: Uses Apple's out-of-process picker when you choose a lock-screen background or a daily QR image. HiCuz SOS never gets library access; it receives only the image you tap.
- **Photos (Add Only)**: Requested only when you tap **Save Lock Screen Wallpaper** to export the generated PNG image into your Photos library.
- **Microphone**: Requested only when you explicitly start an SOS audio recording. Clips stay stored locally and are shared only when you tap Share.

### 4. Important Safety Disclaimer
HiCuz SOS is a personal lock-screen wallpaper, bilingual phrase, and Apple native safety navigation utility. **It is NOT an official emergency dispatch service (such as 911 / 112 / 999) and does not replace Apple's native Emergency SOS or local emergency services.** Always dial local emergency services or trigger iPhone's built-in Emergency SOS first in any life-threatening emergency.

### 5. Support & Contributions
For bug reports, questions, or contributing local overseas survival guides, email **hefangsheng@gmail.com** or open an issue in the public `hicuz-survival-skill` repository.

---

## 中文说明

### 1. 数据收集：**不收集任何用户数据**
HiCuz SOS 是一款 100% 离线优先的本地工具。**本 App 无需注册登录、无云端后端服务器、无广告、无第三方统计与追踪 SDK，绝不收集、上传或出售您的任何个人数据。**

### 2. 本机存储
- 您填写的紧急联系人、所在地区、母语、锁屏样式与日常二维码备注仅保存在您的 iPhone 本机（`UserDefaults`）。
- 您导入的 AI 生存包以 JSON 文件形式保存在 App 自己的 Documents 目录，不上传任何服务器（提示：Documents 普通文件可能随您本机的系统备份一并备份；求助录音与日常二维码图片已显式排除在系统备份之外）。
- 卸载 App 会清除 App 自有数据，但**不会**删除您已导出到「照片」的壁纸，也不会撤回您已通过分享面板 / 短信 / 邮件发出的副本——那些保存在 Apple「照片」或收件人那里。

### 2.1 相册：只走系统选择器
- 选择自定义锁屏背景图或日常二维码时使用苹果**系统照片选择器**。App 不会获得相册访问权限，只接收您点选的那一张图片。
- 自定义锁屏背景图**仅在当前预览会话的内存中保存**（仅在您主动点保存壁纸时随 PNG 写入相册）；日常二维码图片会保存在 App 自己的容器内（已排除系统备份），直到您更换或移除。

### 2.2 定位缓存与苹果反向地理编码
- 仅当您点击定位、发送求助短信/邮件、复制求援文案或一键填入 AI 位置时才请求定位，不做后台追踪。
- 为把坐标转成可读地址，App 会调用苹果 `CLGeocoder` 做反向地理编码；坐标按苹果隐私条款与苹果交换，不会发送给开发者。
- 最近一次定位会带时间戳缓存本机，最长 **6 小时**，超过 6 小时默认不再写入求援草稿。您可在 App 内一键清除内存与缓存定位，卸载 App 时也会一并清除。

### 2.3 紧急录音
- 仅在您主动点击录音时开始，并在 App 持有音频会话期间持续（来电、锁屏或其他 App 抢占麦克风会中断并自动续录）。
- 录音片段**只保存在本机** Documents 目录；只有您点击分享时才会发出，不会自动上传。
- 片段旁可能保留一个很小的崩溃日志，用于把被异常中断的录音标记为「恢复片段」。

### 2.4 复制与分享
- 「复制」与分享面板只在您点按时执行；之后由您选择的目标 App 或服务（短信、邮件、其他已安装 App、剪贴板工具等）决定数据去向。

### 2.5 内购（StoreKit 2）
- 唯一的内购是可选的**一次性非消耗型**商品（Supporter Edition Skins）。交易由苹果处理，App 只收到 StoreKit 签名交易/权益并在本机记录解锁状态；开发者不会收到您的姓名、支付信息或 Apple 账号。
- 退款与撤销通过重新查询 StoreKit 反映，开发者不收集任何购买数据。

### 3. 按需权限说明
- **通讯录选择**：采用苹果系统级隐私选择器（`CNContactPickerViewController`），App 不会请求读取您的整个通讯录，仅接收您手动点选的那一位联系人。
- **定位（使用期间）**：仅在您主动点击定位、发求助短信/邮件、复制求援文案或一键填入 AI 位置时触发，不会在后台追踪位置；地址反查走苹果 `CLGeocoder`，不会发给开发者。
- **相册（系统选择器，读取一张）**：选择锁屏背景图或日常二维码时使用系统级照片选择器，App 不获取相册权限，只接收您点选的那一张图片。
- **相册（仅添加）**：仅在您点击「保存锁屏壁纸到相册」时写入一张壁纸图片。
- **麦克风**：仅在您手动开启求助录音时使用；录音保存在本机，只有您点击分享时才发出。

### 4. 安全免责声明
HiCuz SOS 为个人应急锁屏壁纸、双语求助卡与苹果原生安全指引工具，**并非官方急救调度服务（如 911 / 112 / 999），亦不替代 iPhone 系统自带的「紧急联络 SOS」**。遇危及生命情况请第一时间拨打当地急救电话或使用苹果原生紧急联络 SOS。

### 5. 技术支持与攻略投稿
如遇问题或希望补充当地海外生存攻略，请发邮件至 **hefangsheng@gmail.com**。
