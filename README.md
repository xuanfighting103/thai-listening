# 泰語清濁音與聲調聽辨學習平台｜AI TTS 版本

這是一個針對台灣學習者設計的泰語發音學習平台。

本版本不需要上傳音檔，改用瀏覽器內建的 AI / TTS 語音合成功能播放泰語題目。

## 功能

- 使用瀏覽器 SpeechSynthesis 播放泰語
- 可選擇 Thai / th-TH 語音
- Minimal Pairs 清濁音聽辨
- 聲調聽辨
- 即時答題回饋
- 錯題整理
- localStorage 儲存學習進度
- GitHub Pages 可直接部署

## 專案結構

```text
thai-pronunciation-ai-tts-platform/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
├── data/
│   ├── minimalPairs.json
│   ├── tonePairs.json
│   └── faq.json
└── assets/
    └── .gitkeep
```

## 部署到 GitHub Pages

1. 解壓縮 ZIP
2. 將 `index.html`、`README.md`、`css`、`js`、`data`、`assets` 上傳到 GitHub repository 最外層
3. 進入 Settings
4. 點 Pages
5. Source 選 Deploy from a branch
6. Branch 選 main
7. Folder 選 /root
8. 按 Save
9. 等 1–3 分鐘取得網址

## 注意事項

本平台使用瀏覽器內建語音合成，因此不同裝置可能有不同效果。建議使用 Chrome、Edge 或 Safari。

如果沒有聽到聲音，請確認瀏覽器是否允許播放聲音、是否有 Thai / th-TH 語音，以及手機是否開啟靜音模式。
