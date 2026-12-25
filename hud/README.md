# Director HUD（Meta Ray-Ban Display 導演 HUD）

單檔 600×600 眼鏡 HUD，照 Director Shot Assistant 的 Compass HUD 呈現：頂部「分鏡／鏡頭／提示」三頁籤、SCENE / SHOT / FORMAT / POSITION / 拍攝狀態列、分鏡大圖＋NEXT SHOT。

## 操作
- 左右鍵：換頁（分鏡／鏡頭／提示）
- 上下鍵：換鏡（上一鏡／下一鏡）
- Enter／雙擊：開啟拍攝狀態選單（拍攝中／已拍攝完畢／補拍／正片／取消），上下選擇、Enter 確認，狀態存 localStorage
- 不靠 Escape 返回（眼鏡按返回會退出 app），選單內有「取消／返回」

## 資料注入（重要）
本目錄只備份程式，**不含任何劇本或劇組資料**。`index.html` 內的 `SHOTS` 是範例佔位資料，`IMG_BASE` 是範例圖床路徑。
部署正式版時，由部署流程把真實專案的場次／台詞資料注入 `SHOTS`、把 `IMG_BASE` 改為專案分鏡圖的公開圖床路徑，再部署到公開 HTTPS 網址供眼鏡以捷徑開啟。真實劇本資料不要 commit 進公開 repo。

## 效能
預設開鏡頭頁、不載圖片；切到分鏡頁才懶載入當前一張分鏡圖，頁面本體保持小體積，眼鏡開啟快。
