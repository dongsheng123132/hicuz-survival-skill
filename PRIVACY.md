# HiCuz SOS — Privacy Policy & Support / 隐私政策与技术支持

**Effective Date / 生效日期**: 2026-12-17  
**App**: HiCuz SOS (`com.hequbing.hicuzsos`)  
**Support Contact / 支持联系**: hefangsheng@gmail.com  

---

## English

### 1. Data Collection: **Data Not Collected**
HiCuz SOS works offline for its core features. **We do not operate a backend server for the app, require an account, include advertising or analytics SDKs, or collect or sell your personal data.** iOS services and destinations you choose may use a network.

### 2. On-Device Storage
- Your emergency contacts, chosen region, language preference, lock screen styling, and daily QR label are stored **exclusively on your iPhone** (`UserDefaults`).
- AI survival packs you import are stored as local JSON files in the app's Documents directory. They are never uploaded. Note: iOS may include standard Documents files in your personal iCloud / Finder device backup unless excluded; SOS audio recordings and the saved daily QR image are explicitly marked excluded from backups.
- Deleting the app removes this app-owned data. It does **not** remove photos you exported to the Photos library, or copies you already sent through the share sheet / Messages / Mail — those live in Apple's Photos app or with the recipient.

### 2.1 Photos — system picker only
- Choosing a custom lock-screen background or a daily QR image uses Apple's **system Photos picker**. The app receives only the single image you select, not your library.
- A custom background photo is held **in memory only** for the active preview session and is written to Photos only when you tap Save Lock Screen Wallpaper. A daily QR image is copied into the app's own container (excluded from backups) so it stays available for future exports until you remove it.

### 2.2 Location and caching
- The app requests your location only when you choose a location action, such as preparing an SOS message, copying SOS text or filling in coordinates for a prompt. There is no background tracking. iOS Location Services may use a network. The developer does not receive your location.
- In **version 1.0.2**, the region picker also offers location lookup. The app can send coordinates to Apple's `CLGeocoder` to look up an address under Apple's privacy terms.
- In **versions with Tools → Print wallet cards**, you choose your SOS region from an offline list without granting location access. The app does not request an address lookup. New location records contain only latitude, longitude, accuracy and time.
- The most recent location is cached on the device. A cached location more than **6 hours** old is excluded from SOS drafts. You can clear it in the app. If you share a draft, the recipient may see coordinates and map links.

### 2.3 Emergency audio recordings
- Only an explicit recording action requests the microphone. HiCuz records nearby sound. It does not record phone calls. Recording may continue after you close the SOS panel or lock the phone. A call, spoken phrase or another app can interrupt it. HiCuz tries to resume, but gaps are possible. Tap Stop or cancel the pending retry to end the request.
- In versions with **Record + help**, that action also requests one location fix. A text and an email can use the same fix for up to two minutes. You can skip the location or refresh it. Check and send each draft separately. The SOS shortcut only opens the panel. It doesn’t start the microphone or request your location.
- Clips are saved **locally** in the app's Documents directory. HiCuz does not automatically upload clips or attach them to drafts. If you export one or more original files, you control where they go. Deleting a clip in HiCuz does not delete exported copies.
- A small crash journal may be kept next to a clip so the app can label a clip that was interrupted by a crash.

### 2.4 Clipboard and sharing
- "Copy" actions and the share sheet run only on your tap. What happens next is controlled by the destination app or service you choose (Messages, Mail, another installed app, clipboard managers, etc.).

### 2.5 City guides and external links
- Where available, bundled guides can be searched offline. Your guide selection stays on this device and is separate from your SOS region.
- Opening a source, community search or GitHub link takes you to a third party. The link may include a public city identifier or search terms such as city and language. Their privacy policies apply. GitHub issues are public. Leave out contact details, medical details, precise locations and identity documents.

### 2.6 Purchases
- In-app purchases are disabled in the free release.

### 2.7 Printable wallet cards, where available
- Cards start blank. The editor does not import saved contacts. You can enter up to two phone numbers with permission. Switching back to blank cards or closing the editor clears those entries. The app generates the PDF on your device and keeps no saved draft.
- When you tap Save, the app prepares a protected temporary copy for Files. It removes that copy after you save or cancel. If the app closes unexpectedly during export, it checks for leftover temporary copies on the next launch.
- Anyone with a copy can see the numbers. When you save or print, the destination you choose, such as iCloud Drive or a network printer, can receive the PDF. Deleting the app does not remove exported PDFs or printed copies.

### 3. On-Demand Permissions
- **Contacts Picker**: Uses Apple's out-of-process `CNContactPickerViewController`. HiCuz SOS never requests full access to your address book and only receives the single contact you manually select.
- **Location (When In Use)** is requested for the actions in section 2.2. You can decline and still prepare an SOS draft.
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
HiCuz SOS 的核心功能可离线使用。**本 App 无需注册登录，无自建业务后台、广告或第三方统计与追踪 SDK。开发者不收集或出售您的个人数据。** iOS 系统服务和您选择的目标服务可能使用网络。

### 2. 本机存储
- 您填写的紧急联系人、所在地区、母语、锁屏样式与日常二维码备注仅保存在您的 iPhone 本机（`UserDefaults`）。
- 您导入的 AI 生存包以 JSON 文件形式保存在 App 自己的 Documents 目录，不上传任何服务器（提示：Documents 普通文件可能随您本机的系统备份一并备份；求助录音与日常二维码图片已显式排除在系统备份之外）。
- 卸载 App 会清除 App 自有数据，但**不会**删除您已导出到「照片」的壁纸，也不会撤回您已通过分享面板 / 短信 / 邮件发出的副本——那些保存在 Apple「照片」或收件人那里。

### 2.1 相册：只走系统选择器
- 选择自定义锁屏背景图或日常二维码时使用苹果**系统照片选择器**。App 不会获得相册访问权限，只接收您点选的那一张图片。
- 自定义锁屏背景图**仅在当前预览会话的内存中保存**（仅在您主动点保存壁纸时随 PNG 写入相册）；日常二维码图片会保存在 App 自己的容器内（已排除系统备份），直到您更换或移除。

### 2.2 定位与缓存
- 仅在您主动使用相关功能时请求定位，例如准备求助短信或邮件、复制求助文案或为提示词填入坐标。App 不在后台追踪位置。iOS 定位服务可能使用网络，开发者不会收到您的位置。
- **1.0.2 版**还支持在选择地区时定位。App 可调用 Apple 的 `CLGeocoder` 将坐标转换为地址，坐标按 Apple 的隐私条款发送给 Apple。
- **设有「工具箱 → 打印随身联系卡」的版本**使用离线列表手选 SOS 地区，无需定位权限。App 不发起地址反查，新记录只包含经纬度、精度和时间。
- 最近一次定位缓存在本机。超过 **6 小时**的缓存位置不会写入求助草稿。您可在 App 内清除缓存。若分享草稿，接收方可能看到坐标和地图链接。

### 2.3 紧急录音
- 仅在您点按录音功能时请求麦克风。HiCuz 录制周围声音，不录电话通话。关闭求助页或锁屏后，录音仍可能继续。来电、朗读或其他 App 使用麦克风可能导致中断。HiCuz 会尝试续录，中间可能有空档。点停止或取消等待即可结束。
- 在提供「录音并求助」的版本中，该操作还会请求一次定位。短信和邮件可在两分钟内使用同一份位置。您可跳过定位或重新获取，分别核对并发送草稿。系统快捷指令只打开求助页，不启动麦克风或定位。
- 片段**只保存在本机**的 App 文稿目录，不会自动上传或附在草稿里。导出一段或多段原文件时，保存或分享的目标由您选择。删除 App 内的片段不会删掉已导出的副本。
- 片段旁可能保留一个很小的崩溃日志，用于把被异常中断的录音标记为「恢复片段」。

### 2.4 复制与分享
- 「复制」与分享面板只在您点按时执行；之后由您选择的目标 App 或服务（短信、邮件、其他已安装 App、剪贴板工具等）决定数据去向。

### 2.5 城市指南和外部链接
- 提供内置城市指南的版本可离线搜索。您选择的指南只记在本机，与 SOS 地区分开保存。
- 主动点击资料来源、社群搜索或 GitHub 链接时，会打开第三方服务。链接可能包含公开的城市编号，或城市和语言等搜索词。请留意相应服务的隐私政策。GitHub 反馈公开可见，请勿填写联系方式、病历、精确位置或证件信息。

### 2.6 购买
- 免费版未启用 App 内购买。

### 2.7 随身联系卡（提供此功能的版本）
- 默认空白，编辑页不会读取已保存的联系人。征得同意后，您可以手动填写最多两个号码。切回空白卡或关闭编辑页会清空输入。App 在本机生成 PDF，不保存草稿。
- 点按存储时，App 为系统「文件」准备一份受保护的临时副本，并在保存或取消后清理。如果导出过程中 App 意外关闭，下次启动时会检查并清理残留的临时副本。
- 任何拿到副本的人都能看到卡上的号码。存储或打印时，您选择的目标（如 iCloud 云盘或网络打印机）可以接收 PDF。卸载 App 不会删除已导出的 PDF 或纸质副本。

### 3. 按需权限说明
- **通讯录选择**：采用苹果系统级隐私选择器（`CNContactPickerViewController`），App 不会请求读取您的整个通讯录，仅接收您手动点选的那一位联系人。
- **定位（使用期间）** 仅用于第 2.2 节所列操作。拒绝定位权限后仍可准备求助草稿。
- **相册（系统选择器，读取一张）**：选择锁屏背景图或日常二维码时使用系统级照片选择器，App 不获取相册权限，只接收您点选的那一张图片。
- **相册（仅添加）**：仅在您点击「保存锁屏壁纸到相册」时写入一张壁纸图片。
- **麦克风**：仅在您手动开启求助录音时使用；录音保存在本机，只有您点击分享时才发出。

### 4. 安全免责声明
HiCuz SOS 为个人应急锁屏壁纸、双语求助卡与苹果原生安全指引工具，**并非官方急救调度服务（如 911 / 112 / 999），亦不替代 iPhone 系统自带的「紧急联络 SOS」**。遇危及生命情况请第一时间拨打当地急救电话或使用苹果原生紧急联络 SOS。

### 5. 技术支持与攻略投稿
如遇问题或希望补充当地海外生存攻略，请发邮件至 **hefangsheng@gmail.com**。
