# bobo-saving
# 波波省錢助手🐾 V6

## 部署
1. GitHub 建立 public repository `bobo-saving`。公開網站會公開波波照片與優惠資料，請確認同意。
2. 解壓 ZIP，將內部所有檔案與 images 資料夾上傳至 main 根目錄（不是外層資料夾）。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save。
4. 等待 Pages 顯示網址，Safari 開啟 → 分享 → 加入主畫面。
5. 首次連線開啟後再測試離線。

## 更新
每週查核報告需另外整理為完整 offers.json，保留 schemaVersion、sources、rules、notes；不要只貼新增項目。updatedAt 填實際查核日期。rules 每筆含 id、items、name、rate、source、start、end、note；日期 YYYY-MM-DD。status pending 或 full 不排名；省略 status 表示沿用已確認候選。level1 為低等級回饋，rates 為幣別覆寫，condition 為既有勾選欄位，flat/min/days 為固定回饋及門檻。@general、@bills、@tax、@all 為既有群組。新增複雜條件需同步修改程式，不可假設支援。
GitHub 開啟 offers.json → Edit 或上傳同名檔 → Commit changes；等待部署後 App 按重新整理優惠。

## 限制
資料由 V5 移植，非本次重新查證。尚缺完整會員、稅費、支付優惠。個人等級、核卡日與額度在本機設定；核卡日僅記錄，不自動推定新戶資格。V5 一般卡回饋仍保守列待確認。首次開啟需網路，離線資料可能過期。每週排程不會自動寫入 GitHub。公開網站含波波照片。
