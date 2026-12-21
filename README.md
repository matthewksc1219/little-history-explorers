# 小小歷史探索家 Little History Explorers

![小小歷史探索家圖示](icon.svg)

專為 K1–P3 特殊教育需要（SEN）學童設計的雙語互動歷史學習 WebApp，兼顧家長、老師與治療師的居家輔助及進度追蹤。

## 立即使用

- GitHub Pages：https://matthewksc1219.github.io/little-history-explorers/
- 離線單檔版：下載本倉庫的 `index.html` 後直接開啟。單檔版不依賴外部 CDN，核心流程可離線使用；經 GitHub Pages 開啟時，首次載入需要網絡。

## 主要功能

- **100 個歷史單元**：中國古代至近代人物、香港歷任特首、精選總書記人物、世界偉人，以及 30 個香港本地歷史主題；每個單元有懸念標題、漫畫分格故事、法寶機關、程式內動畫短片（約 30–45 秒、粵語／普通話旁白同步字幕、真離線）、詞彙卡、挑戰同收集卡；傳說與小說情節清楚標示。
- **分級雙語故事**：K1–K3 與 P1–P3 分級故事、三句分段點讀、法寶機關、跟讀金句、詞彙有聲卡、親子貼士與分級挑戰（答錯不扣分）。
- **粵語／普通話朗讀**：瀏覽器 SpeechSynthesis，語速調節、停讀、逐句高亮；無合適語音或麥克風時大字帶讀降級。
- **SEN 無障礙**：粉彩低眩光、閱讀遮罩尺、深呼吸安撫角落、特大字、高對比、減少動畫、專注計時、開關掃描與停留選擇、統一版面（底部大圖示導航、主要按鈕 ≥56px、正文 ≥18px、對比 ≥4.5:1）。
- **一般／進階雙模式**：一般模式大字大掣、今日只做一件事；進階模式開放試點計劃、能力地圖、前後測、內容審核與 AI 分析。
- **遊戲化零挫敗**：每日歷史之星、打卡、心情溫度計、幸運轉盤、法寶配對、記憶翻翻樂、時間軸排排隊、地圖旅程、收藏卡、徽章櫃、可列印獎狀與星星商店；成就星只升不跌、防刷星。
- **家長／老師工具**：多學生檔案、老師模式與課室大螢幕、家長一分鐘週報（最近 7 日本機生成：玩咗幾日、探索／完成單元、小挑戰、跟讀、去得最多、一步建議，一鍵複製三語，唔上傳唔排名）、2／4／6 星期試點計劃、錯因分析、老師一頁報告、JSON／同步碼備份還原與密碼保護備份。

## AI 分析（可選，私隱優先）

- 預設先用**本機規則分析**，不接外部 AI 也可使用。
- 家長／老師可選擇自備最多 5 個 AI Agent Key（免費額度／不綁卡優先，本地 Agent 如 Ollama、LM Studio 私隱優先，付費只列可選並明示收費）。
- Key 只存用戶裝置，絕不上傳後端、匯出時剔除；無 Key 時本機功能照常可用。
- 傳送任何學習資料前，必須先看**匿名匯總預覽**並由成人確認；不傳學生姓名、PIN 或可識別個人資料。詳見 [docs/privacy-and-ai.md](docs/privacy-and-ai.md)。

- **短片影院**：按分類揀片、今日推薦、成人設定連播上限；減少動畫模式自動靜態分鏡；支援瀏覽器可匯出 WebM 畫面版。

## 私隱與廣告

- 學生進度、星星、徽章、心情與家長資料只存訪客自己裝置的瀏覽器（localStorage），不設後端、不收集兒童個人資料。
- 本程式**不賣廣告**，亦無廣告示範位。
- 家長區以算術鎖／PIN 保護；PIN 不明文保存或匯出。

## 語言誠實標示

- 介面以繁體中文（香港用字）為主，故事與朗讀支援粵語及普通話。
- 英文介面目前為**部分翻譯**（成人區與故事頁仍有中文），未宣稱三語完成；補齊排入後續優化。

## 文件

- [產品比較與定位](docs/product-comparison.md)
- [私隱與 AI 護欄](docs/privacy-and-ai.md)

---

## 简体中文摘要

《小小历史探索家》是为 K1–P3 特殊教育需要（SEN）学童设计的双语互动历史学习 WebApp：100 个历史单元（包括世界伟人与 30 个香港本地历史主题），每个单元有程序内动画短片、分级故事与点读、粤语／普通话朗读、阅读尺与安抚角落、零挫败游戏化、家长／老师工具与可选 AI 分析。进度只存访客装置、无广告；AI Key 自备、只存装置，传送资料前先看匿名汇总预览。单档版可离线使用，经 GitHub Pages 开启时首次载入需要网络。英文界面目前为部分翻译。

## English Summary

Little History Explorers is a bilingual interactive history learning web app for K1–P3 learners with special educational needs (SEN): 19 historical figures plus 5 Hong Kong local-history topics, leveled stories with tap-to-read, Cantonese/Mandarin speech, a reading ruler and calm corner, zero-frustration gamification, parent/teacher tools, and optional AI analysis. Progress stays on the visitor's device, there are no ads, and any AI key is user-supplied and stored only on-device, with an anonymized-summary preview before anything is sent. The single-file build works offline; first load via GitHub Pages needs a network connection. The English interface is currently a partial translation.

## 授權

MIT License 開源，冇廣告版、免費、任何人都可以用。見 [LICENSE](LICENSE)。
