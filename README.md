# 嗨，我是 Lother Guo 👋

後端工程師，專注於雲端服務與網路基礎架構。
在趨勢科技擔任 Senior Developer 六年，負責消費者 VPN、推播通知、安全報告寄送等服務的開發與維運，橫跨 AWS、Azure、GCP、OCI。

### 💼 經歷重點
- **趨勢科技・Senior Developer（2020–2026）**：重新設計消費者 VPN 架構，擴展到全球 500+ 台 VPN server、橫跨四朵雲；不停機遷移，切換當天 90% 使用者完成轉移
- **露天拍賣・研發工程師 → 研發主管（2014–2018）**：重寫搜尋索引同步，1 億筆資料從 1 個月縮短到 4 小時

### 🔧 技術方向
- **網路 / VPN**：IPsec、OpenVPN、WireGuard；全球多雲 VPN 服務；跨雲網路串接
- **後端服務**：Go、Python；推播通知（APNs、FCM、SNS）、大量郵件寄送（SES）
- **多雲**：AWS、Azure、GCP、OCI
- **維運自動化**：Ansible、Puppet 跨雲部署範本；Docker；Icinga2 + Grafana 監控

### 🧰 技術棧
`Go` `Python` `PHP` `Java` `TypeScript` · `AWS` `Azure` `GCP` `OCI` `Ubuntu` `Docker` · `Ansible` `Puppet` `Icinga2` `Grafana` `firewalld` · `PostgreSQL` `MySQL` `Redis` `Cassandra` `RabbitMQ` · `Nginx` `HAProxy` · `JavaScript` `Chrome Extension (MV3)`

### 🛠️ 業餘專案
- [lother-dev-infra](https://github.com/Lother/lother-dev-infra)：個人網域 [lother.dev](https://lother.dev/) 實際上線的伺服器設定：自編 Nginx（HTTP/3、嚴格 CSP）、對 Docker 生效的 fail2ban 加自我監控 watchdog、Let's Encrypt DNS-01，封鎖規則附測試與 CI
- [release-pipeline](https://github.com/Lother/release-pipeline)：多 repo 發版與同步管線範本（非同步發版、失敗分級、GitHub App token）
- [leak-guard](https://github.com/Lother/leak-guard)：上傳與 git push 前的 fail-closed 防洩漏檢查工具
- [fp-guard 指紋護盾](https://github.com/Lother/fp-guard)：Chrome 擴充功能，替 Canvas／WebGL／音訊等瀏覽器指紋加入每次不同的雜訊，涵蓋 iframe 與 Worker，並支援分站 proxy 與防 WebRTC 洩漏
- [imgtr 圖片即譯](https://github.com/Lother/imgtr)：Chrome 擴充功能，用 Gemini 辨識網頁圖片裡的文字並翻譯，譯文疊回原圖位置；金鑰只存在本機，不經中間伺服器
- [chatty](https://github.com/Lother/chatty)：Twitch 聊天桌面客戶端（Java）繁中分支：多帳號各自連線與 EventSub、以本機聊天記錄取代第三方服務、分頁窗格分割合併，自建 release 流程（v0.29-tw 起）
- [argus](https://github.com/Lother/argus)：Claude Code agent 監控 VS Code 擴充功能（繁中分支）；自行加入成本分析工具：每個 prompt 的花費、快取重建、大型工具輸出、失敗原因與 sub-agent 統計

### 📝 技術筆記
- [多 repo 發版管線的四個設計決策](https://lother.github.io/notes/release-pipeline.html)

### 📫 聯絡方式
[LinkedIn](https://www.linkedin.com/in/lother) · lotherex@gmail.com
