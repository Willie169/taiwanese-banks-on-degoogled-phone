## Taiwanese Banks on DeGoogled Phone

繁體中文 / 简体中文 / English

臺灣各家銀行應用在 deGoogled Android 手機的相容性測試結果。 / 台湾各家银行应用在 deGoogled Android 手机的兼容性测试结果。 / Compatibility test results of Taiwanese banking apps on deGoogled Android phone.

### 測試環境 / 测试环境 / Test Environment

- Samsung Galaxy S24+ SM-S9260
- Android 16
- OneUI 8.0
- Google Play: 已停用 / 已停用 / disabled
- Google Play Service: 已啟用 / 已启用 / enabled
- Google 帳號 / 账号 / account: 未登入 / 未登录 / not logged in
- root: 從未 / 从未 / never
- 解鎖 / 解锁 / unlock Bootloader: 從未 / 从未 / never
- USB 偵錯 / 调试 / debugging: 已啟用 / 已启用 / enabled
- Shizuku: 運行中 / 运行中 / running
- 測試應用安裝源 / 测试应用安装源 / Tested apps installation source: Aurora Store
- 裝置上存在通過 Obtainium 安裝且已獲得無障礙服務權限的應用 / 设备上存在通过 Obtainium 安装且已获得无障碍服务权限的应用 / Apps installed via Obtainium with Accessibility Service permissions granted on device
- 測試日期 / 测试日期 / Test dates: 2026/12/24-2026/12/26 (YYYY/MM/DD)

### 可進入登入頁面 / 可进入登录页面 / Login Page Accessible

<table>
<tr><th>發布者 / 发布者 / Publisher</th><th>應用名稱與連結 / 应用名称和链接 / App Name and Link</th><th>版本 / 版本 / Version</th><th>備註 / 备注 / Remarks</th></tr>
<tr><td>臺灣銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.bot.ibank">BOT Mobile+</a></td><td>vV1.4.5 (51)</td><td>彈窗告知USB偵錯可能已開啟並詢問是否繼續。 / 弹窗告知USB调试可能已开启并询问是否继续。 / A pop-up states that USB debugging may be turned on and asks whether to continue.</td></tr>
<tr><td>臺灣銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.safego.bot.p.p">臺銀隨身Safe Go</a></td><td>v3.6.0002 (27)</td><td>彈窗告知請勿刷機或越獄。截圖時顯示提醒。 / 弹窗告知请勿刷机或越狱。截屏时显示提醒。 / A pop-up states that do not brush or jailbreak your device. A reminder is displayed when taking screenshots.</td></tr>
<tr><td>台北富邦商業銀行股份有限公司</td><td><a href="https://play.google.com/store/apps/details?id=com.fubon.aibank">Fubon+ Mobile Banking</a></td><td>v1.4.1 (140011)</td><td>彈窗聲稱不建議於root/JB或開啟USB偵錯下使用。截圖時顯示提醒。 / 弹窗声称不建议于root/JB或开启USB调试下使用。截屏时显示提醒。 / A pop-up states that use under root/JB or with USB debugging enabled is not recommended. A reminder is displayed when taking screenshots.</td></tr>
<tr><td>國泰世華銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.catdaybk.mymobibank.android">國泰世華 行動銀行</a></td><td>v7.12.1101.70 (26121012)</td><td></td></tr>
<tr><td>將來商業銀行股份有限公司</td><td><a href="https://play.google.com/store/apps/details?id=com.nextbank.ncbportal">將來銀行 NEXT BANK</a></td><td>v1.23.2 (723)</td><td>彈窗聲稱建議關閉USB偵錯。禁止截圖。 / 弹窗声称建议关闭USB调试。禁止截屏。 / A pop-up states that it is recommended to disable USB debugging. Screenshots are blocked.</td></tr>
<tr><td>Taishin International Bank</td><td><a href="https://play.google.com/store/apps/details?id=tw.com.taishinbank.ccapp">Richart  Life</a></td><td>v5.722 (90360)</td><td>彈窗聲稱請勿使用USB偵錯，但仍可進入登入頁面。截圖時顯示提醒。 / 弹窗声称请勿使用USB调试，但仍可进入登入页面。截屏时显示提醒。 / A pop-up states that please do not use USB debugging, but the login page remains accessible. A reminder is displayed when taking screenshots.</td></tr>
</table>

### 不可用 / 不可用 / Unusable

<table>
<tr><th>發布者 / 发布者 / Publisher</th><th>應用名稱與連結 / 应用名称和链接 / App Name and Link</th><th>版本 / 版本 / Version</th><th>備註 / 备注 / Remarks</th></tr>
<tr><td>元大銀行 Yuanta Commercial Bank</td><td><a href="https://play.google.com/store/apps/details?id=com.yuantabank.bankinginyour.superapp.personal">元大行動銀行 Yuanta Commercial Bank</a></td><td>v1.3.4 (55)</td><td>禁止root、USB偵錯。禁止截圖。 / 禁止root、USB调试。禁止截屏。 / Root and USB debugging are prohibited. Screenshots are blocked.</td></tr>
<tr><td>新光銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.willmobile.mobilebank.skbbank">新光銀行</a></td><td>v5.9.4 (1512211002)</td><td>禁止root、模擬器、安裝自非官方商店。截圖時顯示提醒。 / 禁止root、模拟器、安装自非官方商店。截屏时显示提醒。 / Root, emulators, and installations from unofficial stores are prohibited. A reminder is displayed when taking screenshots.</td></tr>
<tr><td>中華郵政股份有限公司</td><td><a href="https://play.google.com/store/apps/details?id=tw.gov.post.mpost">行動郵局</a></td><td>v1.61.0 (214)</td><td>要求安裝自Google Play。 / 要求安装自Google Play。 / Requires installation via Google Play.</td></tr>
<tr><td>Bank SinoPac</td><td><a href="https://play.google.com/store/apps/details?id=com.sionpac.app.SinoPac">永豐銀行行動銀行</a></td><td>v3.46.0 (26121509)</td><td>要求安裝自Google Play。 / 要求安装自Google Play。 / Requires installation via Google Play.</td></tr>
<tr><td>樂天國際商業銀行股份有限公司</td><td><a href="https://play.google.com/store/apps/details?id=com.ricb.ebank">樂天國際商業銀行</a></td><td>v8.4.0 (80400)</td><td>禁止USB偵錯。 / 禁止USB调试。 / USB debugging is prohibited.</td></tr>
<tr><td>CTBC Bank</td><td><a href="https://play.google.com/store/apps/details?id=com.chinatrust.mobilebank">中國信託行動銀行</a></td><td>v5.2.31 (26120800)</td><td>禁止USB偵錯。截圖預設禁止並提醒可於應用內設定允許。 / 禁止USB调试。截屏预设禁止并提醒可于应用内设定允许。 / USB debugging is prohibited. Screenshots are blocked by default but with a reminder stating that it can be enabled in its in-app settings.</td></tr>
<tr><td>KGI Bank</td><td><a href="https://play.google.com/store/apps/details?id=com.kgib.maib.prod">凱基銀行</a></td><td>v0.24.441349 (441349)</td><td>禁止USB偵錯。截圖時顯示提醒。 / 禁止USB调试。截屏时显示提醒。 / USB debugging is prohibited. A reminder is displayed when taking screenshots.</td></tr>
<tr><td>遠東國際商業銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.feib.mobile.pmb">遠東商銀行動銀行APP2.0</a></td><td>v1.0.3 (14)</td><td>禁止USB偵錯。截圖時顯示提醒。 / 禁止USB调试。截屏时显示提醒。 / USB debugging is prohibited. A reminder is displayed when taking screenshots.</td></tr>
<tr><td>遠東國際商業銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.feib.appbank">遠東商銀行動銀行</a></td><td>v2.0.23 (52)</td><td>顯示偵測到連線風險禁止使用，未說明原因。 / 显示侦测到连线风险禁止使用，未说明原因。 / It is displayed that it detected a connection risk and blocked access without specifying the reason.</td></tr>
<tr><td>MOICA憑證管理中心</td><td><a href="https://play.google.com/store/apps/details?id=tw.gov.moi.tfido">行動自然人憑證</a></td><td>v2.9.0 (261210002)</td><td>禁止開發人員選項、USB偵錯。禁止截圖。另<a href="https://moica.nat.gov.tw/download_1.html">提供 Linux 可用之網頁元件讀取實體晶片卡</a>。 / 禁止开发人员选项、USB调试。禁止截屏。另<a href="https://moica.nat.gov.tw/download_1.html">提供 Linux 可用之网页元件读取实体晶片卡</a>。 / / Developer options and USB debugging are prohibited. Screenshots are blocked. Alternatively, <a href="https://moica.nat.gov.tw/download_1.html">a web component compatible with Linux is provided for reading physical IC card.</a></td></tr>
<tr><td>玉山商業銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.esunbank">玉山行動銀行</a></td><td>v5.0.7 (26120101)</td><td>禁止來自非官方應用商店的應用擁有無障礙服務權限、USB偵錯。禁止截圖。 / 禁止来自非官方应用商店的应用拥有无障碍服务权限、USB调试。禁止截屏。  / Apps from unofficial app store with Accessibility Service permissions and USB deubgging are prohibited. Screenshots are blocked.</td></tr>
<tr><td>玉山商業銀行</td><td><a href="https://play.google.com/store/apps/details?id=com.esunbank.ESUNWALLET">玉山Wallet</a></td><td>v5.5.0 (389)</td><td>禁止USB偵錯。禁止截圖。 / 禁止USB调试。禁止截屏。 / USB debugging is prohibited. Screenshots are blocked.</td></tr>
<tr><td>Taishin International Bank</td><td><a href="https://play.google.com/store/apps/details?id=tw.com.taishinbank.mobile">台新銀行「行動銀行」</a></td><td>v8.39.1 (83901)</td><td>禁止來自非官方應用商店的應用擁有無障礙服務、遠端控制、螢幕控制等權限，並於確認後退出。 / 禁止来自非官方应用商店的应用拥有无障碍服务、远端控制、萤幕控制等权限，并于确认后退出。  / Apps from unofficial app store with Accessibility Service, remote control, scrreen control, etc. permissions are prohibited, and it exits after confirmation.</td></tr>
<tr><td>Taishin International Bank</td><td><a href="https://play.google.com/store/apps/details?id=tw.com.taishinbank.richart">Richart</a></td><td>v3.17.60 (31754)</td><td>禁止來自非官方應用商店的應用擁有無障礙服務、遠端控制、螢幕控制等權限，並於確認後退出。 / 禁止来自非官方应用商店的应用拥有无障碍服务、远端控制、萤幕控制等权限，并于确认后退出。  / Apps from unofficial app store with Accessibility Service, remote control, scrreen control, etc. permissions are prohibited, and it exits after confirmation.</td></tr>
</table>

### 截圖 / 截屏 / Screenshots

部分應用之截圖位於 [screenshots](screenshots)。 / 部分应用之截屏位于 [screenshots](screenshots)。 / Screenshots of some applications are in [screenshots](screenshots).

### LICENSE

[MIT LICENSE](LICENSE.txt)
