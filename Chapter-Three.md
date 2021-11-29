# 第三章 方法與架構

## 3.1 系統分析

### 3.1.1 需求分析

主要須完成三大功能需求： 
1. 基本資料與履歷功能<br />整合NID資料，並提供學生及校友新增個人額外資料。<br />提供上傳個人履歷並交由專業審查員批閱，提升履歷品質增加面試成功機率。
2. 企業方公告職缺功能<br />提供徵才功能，企業可舉辦徵才活動提供職缺。<br />提供活動舉辦功能，讓學生及校友能夠更了解業界生態。
3. 活動報名與審核功能<br />提供學生及校友報名由企業或校方主辦之一般活動或系列活動。<br />提供活動管理功能，可限制活動參與人數並決定是否啟用實名審核。

### 3.1.2 競品分析

<table>
    <caption>表 1 競品分析表</caption>
    <tr>
        <th></th>
        <th>職缺管理</th>
        <th>活動功能</th>
        <th>實習專區</th>
        <th>線上履歷</th>
        <th>完善的個資保護</th>
    </tr>
    <tr>
        <th>104 人力銀行</th>
        <td>O</td>
        <td>X</td>
        <td>X</td>
        <td>O</td>
        <td>X</td>
    </tr>
    <tr>
        <th>逢甲資工產學實習管理系統</th>
        <td>O</td>
        <td>X</td>
        <td>O</td>
        <td>X</td>
        <td>X</td>
    </tr>
    <tr>
        <th>TsheThauLoo</th>
        <td>O</td>
        <td>O</td>
        <td>O</td>
        <td>O</td>
        <td>O</td>
    </tr>
</table>

## 3.2 系統設計

### 3.2.1 系統功能設計

<table>
    <caption>表 2 一般使用者說明</caption>
    <tr>
        <th colspan="3">帳號相關模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>註冊、登入</td>
        <td>一般登入<br />透過 NID 認證身分模組登入</td>
        <td></td>
    </tr>
    <tr>
        <td>帳戶資料設定</td>
        <td>使用者帳號<br />密碼設定</td>
        <td></td>
    </tr>
    <tr>
        <td>個人資料設定</td>
        <td>身分證號、姓名、性別、出生年月日</td>
        <td>不可更改</td>
    </tr>
    <tr>
        <td>通訊資料設定</td>
        <td>信箱、電話號碼、通訊地址</td>
        <td>更改後需要驗證的資料</td>
    </tr>
    <tr>
        <td>學生相關資料<br />(校友)</td>
        <td>畢業年分、學院、系所</td>
        <td>驗證後不可更改的資料</td>
    </tr>
    <tr>
        <td>學生相關資料<br />(學生)</td>
        <td>學院、系所及班級</td>
        <td>NID</td>
    </tr>
    <tr>
        <td>身份認證驗證</td>
        <td>上傳身分證輔助</td>
        <td>驗證後不可更改的資料</td>
    </tr>
    <tr>
        <th colspan="3">身分驗證模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>個人資料驗證</td>
        <td>個人資料設定完成後，經由校方認證</td>
        <td>不可更改</td>
    </tr>
    <tr>
        <td>學生相關資料驗證</td>
        <td>學生相關資料設定完成後，經由校方認證</td>
        <td>不可更改</td>
    </tr>
    <tr>
        <td>通訊資料驗證</td>
        <td>信箱、電話號碼設定完成後，經由系統寄送確認信認證<br />通訊地址設定完成後，經由校方認證</td>
        <td>異動後需重新驗證</td>
    </tr>
    <tr>
        <th colspan="3">履歷模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>上傳履歷</td>
        <td>上傳個人履歷</td>
        <td></td>
    </tr>
    <tr>
        <td>管理履歷</td>
        <td>管理已送出之履歷</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">活動模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>報名活動</td>
        <td>報名一般活動<br />報名系列活動</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">NID 認證身分模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>區分使用者身分</td>
        <td>在校生、教職員及校友</td>
        <td></td>
    </tr>
    <tr>
        <td>基本資料帶入</td>
        <td>基本資料自動帶入</td>
        <td>學號、姓名、學院、系所及班級等資訊</td>
    </tr>
    <tr>
        <td>非必要功能隱藏</td>
        <td>隱藏在校生、教職員帳戶資訊設定介面<br />隱藏教職員履歷模組的上傳個人履歷功能</td>
        <td></td>
    </tr>
</table>

<table>
    <caption>表 3 審查員說明</caption>
    <tr>
        <th colspan="3">帳號相關模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>註冊、登入</td>
        <td>一般登入</td>
        <td></td>
    </tr>
    <tr>
        <td>帳戶資料設定</td>
        <td>使用者帳號<br />密碼設定</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">履歷模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>批改履歷</td>
        <td>批改一般使用者投遞之履歷</td>
        <td>由管理員派發</td>
    </tr>
</table>

<table>
    <caption>表 4 管理員說明</caption>
    <tr>
        <th colspan="3">帳號相關模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>註冊、登入</td>
        <td>一般登入<br />透過 NID 認證身分模組登入</td>
        <td></td>
    </tr>
    <tr>
        <td>帳戶資料設定</td>
        <td>使用者帳號<br />密碼設定</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">身分驗證模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>驗證使用者資料</td>
        <td>驗證一般使用者相關資料設定</td>
        <td></td>
    </tr>
    <tr>
        <td>驗證使用者更動資料</td>
        <td>驗證一般使用者可異動資料</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">履歷模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>派發履歷</td>
        <td>派發一般使用者投遞之履歷給予審查員</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">活動模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>建立活動</td>
        <td>建立一般活動<br />建立系列活動</td>
        <td></td>
    </tr>
    <tr>
        <td>管理活動</td>
        <td>活動資訊管理<br />活動人數限制<br />活動簽到</td>
        <td></td>
    </tr>
    <tr>
        <td>授權活動</td>
        <td>邀請企業共同管理系列活動</td>
        <td></td>
    </tr>
    <tr>
        <td>啟用實名審核</td>
        <td>檢驗參與者個人資訊是否正確<br />蒐集參與者個人資料用於活動保險</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">NID 認證身分模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>基本資料帶入</td>
        <td>基本資料自動帶入</td>
        <td>職員號、姓名、單位等資訊</td>
    </tr>
</table>

<table>
    <caption>表 5 企業使用者說明</caption>
    <tr>
        <th colspan="3">帳號相關模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>註冊、登入</td>
        <td>一般登入<br />透過 NID 認證身分模組登入</td>
        <td></td>
    </tr>
    <tr>
        <td>帳戶資料設定</td>
        <td>使用者帳號<br />密碼設定</td>
        <td></td>
    </tr>
    <tr>
        <td>負責人資料設定</td>
        <td>姓名、性別</td>
        <td>更動後需驗證</td>
    </tr>
    <tr>
        <td>通訊資料設定</td>
        <td>信箱、電話號碼、通訊地址</td>
        <td>更動後需驗證</td>
    </tr>
    <tr>
        <td>身分認證驗證</td>
        <td>上傳企業資料輔助</td>
        <td></td>
    </tr>
    <tr>
        <th colspan="3">活動模組</th>
    </tr>
    <tr>
        <th>功能</th>
        <th>說明</th>
        <th>備註</th>
    </tr>
    <tr>
        <td>管理活動</td>
        <td>活動資訊管理<br />活動簽到</td>
        <td></td>
    </tr>
    <tr>
        <td>管理職缺</td>
        <td>管理徵才子活動職缺說明</td>
        <td></td>
    </tr>
</table>

### 3.2.2 程式流程設計

![圖 2 帳號相關功能流程圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/1.webp)

![圖 3 活動流程圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/2.webp)

![圖 4 履歷活動流程圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/3.webp)

## 3.3 系統實作

![圖 5 系統架構圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/4.webp)

在前端框架中較有名氣的主要為 Angular、React 及 Vue。Angular 在三者中在往後的版本升級的策略相較於 React 及 Vue 更加完善。且 Angular 透過 TypeScript 強型別語言做為開發基礎，擁有完整的開發體驗、較佳的速度與效能作為其競爭優勢。

在後端框架的部分，.Net 5 是微軟與開源社群共同開發的跨平台 Web 開發框架，可使用 C# 做為程式開發語言，具物件導向架構與強型別語言的特性，且其完善的官方文件與數量做眾多的擴充套件對開發者有相當大的幫助，因此本專案決定採用此框架來做為後端開發使用。

在資料庫的部分選用 SQLite，其在管理與所需資源方面相較於其他資料庫來的更加輕量。此外 SQLite 是基於單一文件並且格式定義明確的資料庫，使其攜性及跨平台性的表現極佳，備份資料也很方便。

### 3.3.1 資料庫設計

![圖 6 資料庫架構](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/5.webp)

![圖 7 資料庫 ER Model](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/6.webp)

![圖 8 使用者相關資料表](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/7.webp)

![圖 9 企業相關資料表](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/8.webp)

![圖 10 一般活動資料表](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/9.webp)

![圖 11 系列活動資料表](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/10.webp)

### 3.3.2 前端介面設計

1. 註冊功能

![圖 12 註冊功能示意圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/11.webp)

2. 登入功能

![圖 13 登入功能示意圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/12.webp)

3. 活動功能

![圖 14 活動建立示意圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/13.webp)

![圖 15 活動報名示意圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/14.webp)

4. 履歷功能

![圖 16 履歷功能示意圖](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/15.webp)

### 3.3.3 後端系統開發

![圖 17 登入檢查程式碼說明](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/16.webp)

![圖 18 檢查權限程式碼](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/17.webp)

![圖 19 上傳履歷程式碼說明](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/18.webp)

![圖 20 企業使用者註冊程式碼說明](/D0683497/TsheThauLoo/wiki/images/Chapter-Three/19.webp)
