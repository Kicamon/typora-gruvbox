# Typora Gruvbox Dark Theme
Based on newsprint

## 字体

主题已内嵌两款字体（`gruvbox/` 目录），**装主题即生效，无需额外安装**：

| 用途 | 字体 | 内嵌文件 |
| --- | --- | --- |
| 英文 / 数字 | [Maple Mono](https://github.com/subframe7536/maple-font) | `maple-mono-{regular,italic,bold,bolditalic}.woff2`（约 320 KB） |
| 中文 | [Source Han Sans / 思源黑体](https://github.com/adobe-fonts/source-han-sans) | `source-han-sans-sc-{regular,bold}.woff2`（约 12 MB，全字库未裁剪） |

- 字体栈定义在 `gruvbox.css` 顶部的 `:root` 中（`--font-en` / `--font-zh`），可自行替换。
- 内嵌字体加载失败时，按栈顺序降级到系统字体（Maple Mono NF / JetBrains Mono / Menlo；思源黑体 / Noto Sans CJK / 系统黑体）。
- 导出的 HTML / PDF 中，如果本地字体文件不可用，会通过顶部的 Google Fonts 引入兜底：Noto Sans SC（中）+ JetBrains Mono（英）。
- 内嵌字体仅供个人使用，均采用 SIL Open Font License 1.1，许可原文见 `gruvbox/LICENSE-*.txt`。
- `gruvbox/` 下残留的 4 个 `pt-serif-*.woff2` 已无引用（旧版英文衬线字体），可以删除。

![gruvbox](https://private-user-images.githubusercontent.com/96783720/509086602-11f0aa90-6720-442b-ac4d-3a1ea159ccb0.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjI4OTkwMDYsIm5iZiI6MTc2Mjg5ODcwNiwicGF0aCI6Ii85Njc4MzcyMC81MDkwODY2MDItMTFmMGFhOTAtNjcyMC00NDJiLWFjNGQtM2ExZWExNTljY2IwLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTExMTElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMTExVDIyMDUwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWViODZhZmRkNWNkODIwNDAyNjFjYjZiZmE1MDg5NDhkNWVlYTBiZTdkZjgwNTlhZDgyY2FlYWM3YjJkNjE4Y2UmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.M5UhinG9wkKffkWGzCXrfcG2BbOq1gPnYYFsCcK_Hqc)
![gruvbox](https://private-user-images.githubusercontent.com/96783720/512955258-05a40137-ec31-429a-91d0-4e930ffec0ee.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjI4OTkwOTUsIm5iZiI6MTc2Mjg5ODc5NSwicGF0aCI6Ii85Njc4MzcyMC81MTI5NTUyNTgtMDVhNDAxMzctZWMzMS00MjlhLTkxZDAtNGU5MzBmZmVjMGVlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTExMTElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMTExVDIyMDYzNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTVlNDA5NmYzYjQ2Y2I3ZTdjOThkM2JjM2M2N2NjZTQ1NGRjYTZlZjhmOTgxNGYwZDEyZGM3NjY0Njc3Mjg5Y2ImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.wah_XjsScbmMopR1P8DcAPpkrTceRUXUNhh40p0wa9Q)
