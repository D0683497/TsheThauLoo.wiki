# 第三次專題進度報告（學期末）

專題名稱：Tshe Thau Loo（找工作）

成員：柯利韋（資訊四丙）、林洧彥（資訊四乙）

## 一、工作與進度報告

1. 完成使用者、履歷、公司資料、職缺資料表
2. 完成使用者登入與授權功能
3. 完成履歷功能
4. 完成求職功能
5. 完成活動功能

## 二、自評項目（請勾選）

| 審查項目 | 非常同意 | 同意 | 普通 | 不同意 | 非常不同意 | 補充說明（必填） |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| 依據專題目標訂定計畫 |  |  | :heavy_check_mark: |  |  | （:black_medium_square:已 :white_medium_square:未）於時限內完成專題計畫提案書 |
| 充分使用建置專題所需的工具語言或系統的使用方式及建置原理 |  | :heavy_check_mark: |  |  |  | 專題使用何種程式語言/套件/設備：<br />C#<br />ASP.NET Core 3.1<br />Entity Framework Core<br />TypeScript<br />Angular 10<br />Angular Material UI<br />RxJS<br />JWT<br />SweetAlert2<br />@dicebear/avatars<br />Quill<br />SQLite<br />Rider<br />Visual Studio<br />Visual Studio Code<br />Data Grid<br />Postman<br />Github<br />FluentValidation<br />AutoMapper |
| 與指導老師 meeting 時，能清楚說明進度、使用工具及解決問題。 |  |  | :heavy_check_mark: |  |  | 本次進度使用到的技術/工具：<br />C#<br />ASP.NET Core 3.1<br />Entity Framework Core<br />TypeScript<br />Angular 10<br />Angular Material UI<br />RxJS<br />JWT<br />SweetAlert2<br />@dicebear/avatars<br />Quill<br />SQLite<br />Rider<br />Visual Studio<br />Visual Studio Code<br />Data Grid<br />Postman<br />Github<br />FluentValidation<br />AutoMapper |
| 具備專題進度與時程掌控的能力。 |  |  | :heavy_check_mark: |  |  | 目前約完成 70% 之進度，比預計的進度：（:white_medium_square:稍微 :black_medium_square:嚴重）（:black_medium_square:落後 :white_medium_square:超前）。<br />主要原因與改善措施：前期規劃太久，程式碼來不及實作，正在加緊實作。 |
| 於系統開發期間，能提出系統潛在問題或對開發時程提出修正方案。 |  | :heavy_check_mark: |  |  |  | 發掘之潛在問題：驗證程式碼全部都在 controller 裡面導致後續要修改時不好改。<br />修正方案：使用 FluentValidation 套件將跟驗證相關的程式碼全部放一起。 |
| 開發系統時，組員有不同意見能透過溝通解決此一問題。 |  |  | :heavy_check_mark: |  |  |  |
| 遭遇問題時，能提出或尋找問題解決方法。 |  | :heavy_check_mark: |  |  |  | 遭遇問題（實作、技術或溝通問題等）請描述遭遇問題/目前解決進度/解決方法/未解決原因：JWT Token 在送出後無法註銷，導致只要拿到這組 Token 就可以完成使用者的所有操作，解決方法為將核發出的 Token 紀錄，使用者可以手動將 Token 加入黑名單，加入黑名單的 Token 將無法再使用，因還在開發其他功能，所以此問題暫時擱置。 |
| 撰寫文件或使用工具時，瞭解智慧財產權、隱私權及資訊倫理重要性。 | :heavy_check_mark: |  |  |  |  | 專題報告是否註記參考資訊：:black_medium_square:是 :white_medium_square:否 |
| 於專題製作過程，透過指導老師或自學方式，學習慧財產權、隱私權、資訊倫理與相關法規。 |  | :heavy_check_mark: |  |  |  | 你認識了那些法規(慧財產權、隱私權、資訊倫理與相關法規)：智慧財產權、個資法、隱私權、Github License |
| 能掌握指導老師要求使用之工具與知識。 |  |  | :heavy_check_mark: |  |  | 指導老師要求之工具/知識：Google 文件<br />學習狀況：已掌握 |
| 整合多項資訊技術或使用多種工具完成專題系統。 | :heavy_check_mark: |  |  |  |  | 題使用了那些技術/工具：<br />C#<br />ASP.NET Core 3.1<br />Entity Framework Core<br />TypeScript<br />Angular 10<br />Angular Material UI<br />RxJS<br />JWT<br />SweetAlert2<br />@dicebear/avatars<br />Quill<br />SQLite<br />Rider<br />Visual Studio<br />Visual Studio Code<br />Data Grid<br />Postman<br />Github<br />FluentValidation<br />AutoMapper |
