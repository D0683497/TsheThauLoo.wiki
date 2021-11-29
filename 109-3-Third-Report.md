# 第三次專題進度報告（學期末）

專題名稱：Tshe Thau Loo（找工作）

成員：柯利韋（資訊四丙）、林洧彥（資訊四乙）

## 一、工作與進度報告

已完成 80% 左右，大部分重點功能皆以完善，目前正在優化及添加一些細部功能使專案更加完善。專案已經進入尾聲，最終專題報告目前差不多也快完成了，在資料庫的模型與流程設計上，在優化過後與剛開始專案的設計有了不少變動，資料庫圖表部分已經更新完成，而部分有變動的流程圖也已經完成修訂。

## 二、自評項目（請勾選）

| 審查項目 | 非常同意 | 同意 | 普通 | 不同意 | 非常不同意 | 補充說明（必填） |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| 依據專題目標訂定計畫 |  |  | :heavy_check_mark: |  |  | （:black_medium_square:已 :white_medium_square:未）於時限內完成專題計畫提案書 |
| 充分使用建置專題所需的工具語言或系統的使用方式及建置原理 |  | :heavy_check_mark: |  |  |  | 專題使用何種程式語言/套件/設備：<br />C#<br />.NET 5<br />TypeScript<br />Angular<br />JWT<br />SQLite<br />Visual Studio<br />Visual Studio Code<br />Github<br />逢甲大學 OAuth |
| 與指導老師 meeting 時，能清楚說明進度、使用工具及解決問題。 |  | :heavy_check_mark: |  |  |  | 本次進度使用到的技術/工具：<br />.NET 5<br />Entity Framework Core<br />TypeScript<br />Angular<br />Angular Material UI<br />JWT<br />SweetAlert2<br />SQLite<br />Visual Studio<br />Visual Studio Code<br />Data Grid<br />Postman<br />Github<br />FluentValidation<br />AutoMapper<br />逢甲大學 OAuth |
| 具備專題進度與時程掌控的能力。 |  |  |  | :heavy_check_mark: |  | 目前約完成 80% 之進度，比預計的進度：（:white_medium_square:稍微 :black_medium_square:嚴重）（:black_medium_square:落後 :white_medium_square:超前）。<br />主要原因與改善措施：資料庫的模型與流程設計上與前期設計上有不小的更動。 |
| 於系統開發期間，能提出系統潛在問題或對開發時程提出修正方案。 |  | :heavy_check_mark: |  |  |  | 發掘之潛在問題：使用者的 access_token 如果外洩將會取得完整的帳戶控制權，且無法撤銷。<br />修正方案：使用 Identity 框架的使用者資料表中的 SecurityStamp，在每次需要授權時檢查此欄位，如不符合代表此使用者的狀態已經變更。 |
| 開發系統時，組員有不同意見能透過溝通解決此一問題。 |  |  | :heavy_check_mark: |  |  |  |
| 遭遇問題時，能提出或尋找問題解決方法。 |  | :heavy_check_mark: |  |  |  |  |
| 撰寫文件或使用工具時，瞭解智慧財產權、隱私權及資訊倫理重要性。 | :heavy_check_mark: |  |  |  |  | 專題報告是否註記參考資訊：:black_medium_square:是 :white_medium_square:否 |
| 於專題製作過程，透過指導老師或自學方式，學習慧財產權、隱私權、資訊倫理與相關法規。 |  | :heavy_check_mark: |  |  |  | 你認識了那些法規(慧財產權、隱私權、資訊倫理與相關法規)：智慧財產權、個資法、隱私權、Github License |
| 能掌握指導老師要求使用之工具與知識。 |  |  | :heavy_check_mark: |  |  |  |
| 整合多項資訊技術或使用多種工具完成專題系統。 |  | :heavy_check_mark: |  |  |  | 專題使用了那些技術/工具：<br />C#<br />.NET 5<br />Entity Framework Core<br />TypeScript<br />Angular<br />Angular Material UI<br />JWT<br />SweetAlert2<br />SQLite<br />Visual Studio<br />Visual Studio Code<br />Data Grid<br />Postman<br />Github<br />FluentValidation<br />AutoMapper<br />逢甲大學 OAuth |
