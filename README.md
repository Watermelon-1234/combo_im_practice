# 🌶️ 宮保拼音動態鍵位解析器 (Gongbao Pinyin Parser)

一個基於網頁的互動式工具，旨在幫助初學者學習 **宮保拼音 (Gongbao Pinyin)** 的按鍵邏輯。使用者只需輸入中文，系統便會自動「還原」漢語拼音的外衣，拆解為宮保底層韻母，並在虛擬鍵盤上動態顯示指法。

**主要由 gemini 完成**

## ✨ 特色功能

- **動態鍵位預覽**：滑鼠懸停在解析結果上，上方虛擬鍵盤會即時亮起對應的指法。
- **拼音還原邏輯**：嚴格遵循漢語拼音方案，處理零聲母（y, w）與省略元音（iu, ui, un）的還原。
- **響應式虛擬鍵盤**：精美的鍵盤佈局，包含橋接按鍵與特殊註解提示。
- **優化閱讀體驗**：解析結果清單具備獨立滾動條，確保鍵盤始終固定在視線中心。

## 🛠️ 使用技術

- **HTML5 / CSS3**: 自定義滾動條與發光動畫。
- **JavaScript (Vanilla JS)**: 核心解析邏輯與 DOM 操作。
- **[pinyin-pro](https://github.com/zh-pinyin/pinyin-pro)**: 高性能的中文轉拼音庫。

## 📖 宮保拼音簡介
https://github.com/rime/home/wiki/ComboPinyin

如果要使用 宮保拼音 請安裝 Rime


## 🚀 快速開始

直接開啟連結：https://watermelon-1234.github.io/combo_im_practice/