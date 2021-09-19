# NCKU STUDY 開發環境設定



## 【1】 安裝xampp(Apache + php + phpMyAdmin)
### 1-1. 下載(php>7)
[https://www.apachefriends.org/zh_tw/download.html](https://www.apachefriends.org/zh_tw/download.html)
### 1-2. 選擇以下選項
![](https://i.imgur.com/j7KaI6V.png)
### 1-3. 開啟Apach和php
![](https://i.imgur.com/aCMC8mx.png)
### 1-4. 開啟phpMyAdmin
![](https://i.imgur.com/zt4n75f.png)


### 1-5. 新增使用者
![](https://i.imgur.com/vikxemd.png)
![](https://i.imgur.com/Vv5A1rj.png)

### 1-6. 名稱為`nckutrans`，密碼隨便
![](https://i.imgur.com/4nivKaX.png)

### 1-7. 在nckutrans資料庫執行以下SQL
```sql

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";

CREATE TABLE `college` (
  `id` int(11) NOT NULL,
  `name` text COLLATE utf8mb4_unicode_ci,
  `english` text COLLATE utf8mb4_unicode_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- 資料表的匯出資料 `college`
--

INSERT INTO `college` (`id`, `name`, `english`) VALUES
(1, '文學院', 'LIB'),
(2, '理學院', 'SCE'),
(3, '工學院', 'ENG'),
(4, '管理學院', 'MAN'),
(5, '醫學院', 'MC'),
(6, '社會科學院', 'SOC'),
(7, '電資學院', 'EECS'),
(8, '規設院', 'CPD'),
(9, '生科院', 'BIO'),
(10, '其他', 'NON');

-- --------------------------------------------------------

--
-- 資料表結構 `department`
--

CREATE TABLE `department` (
  `id` int(11) NOT NULL,
  `name` text COLLATE utf8mb4_unicode_ci,
  `college` text COLLATE utf8mb4_unicode_ci
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- 資料表的匯出資料 `department`
--

INSERT INTO `department` (`id`, `name`, `college`) VALUES
(1, '中文系', '文學院'),
(2, '外文系', '文學院'),
(3, '數學系', '理學院'),
(4, '台文系', '文學院'),
(5, '物理系', '理學院'),
(6, '化學系', '理學院'),
(7, '地科系', '理學院'),
(8, '光電系', '理學院'),
(9, '機械系', '工學院'),
(10, '化工系', '工學院'),
(11, '材料系', '工學院'),
(12, '資源系', '工學院'),
(13, '土木系', '工學院'),
(14, '水利系', '工學院'),
(15, '工科系', '工學院'),
(16, '系統系', '工學院'),
(17, '航太系', '工學院'),
(18, '環工系', '工學院'),
(19, '測量系', '工學院'),
(20, '醫工系', '工學院'),
(21, '能源學程', '工學院'),
(22, '工資系', '管理學院'),
(23, '交管系', '管理學院'),
(24, '企管系', '管理學院'),
(25, '統計系', '管理學院'),
(26, '會計系', '管理學院'),
(27, '醫學系', '醫學院'),
(28, '牙醫系', '醫學院'),
(29, '醫技系', '醫學院'),
(30, '護理系', '醫學院'),
(31, '職治系', '醫學院'),
(32, '物治系', '醫學院'),
(33, '藥學系', '醫學院'),
(34, '政治系', '社會科學院'),
(35, '經濟系', '社會科學院'),
(36, '法律系', '社會科學院'),
(37, '心理系', '社會科學院'),
(38, '電機系', '電資學院'),
(39, '資訊系', '電資學院'),
(40, '建築系', '規設院'),
(41, '都計系', '規設院'),
(42, '工設系', '規設院'),
(43, '生科系', '生科院'),
(44, '生技系', '生科院'),
(45, '不分系', '其他'),
(46, '歷史系', '文學院');

-- --------------------------------------------------------

--
-- 資料表結構 `major`
--

CREATE TABLE `major` (
  `id` int(11) NOT NULL,
  `category` varchar(256) CHARACTER SET utf8mb4 NOT NULL DEFAULT '轉系',
  `rank_1` text NOT NULL,
  `rank_2` text NOT NULL,
  `year` int(3) NOT NULL,
  `score` float NOT NULL,
  `isPass` varchar(10) NOT NULL DEFAULT 'true',
  `out_maj` text NOT NULL,
  `in_maj` text NOT NULL,
  `department` text CHARACTER SET utf16 NOT NULL,
  `comment` text CHARACTER SET utf8mb4 NOT NULL,
  `confirm` varchar(7) NOT NULL DEFAULT 'false'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- 資料表結構 `migrations`
--

CREATE TABLE `migrations` (
  `id` int(10) UNSIGNED NOT NULL,
  `migration` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `batch` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- --------------------------------------------------------

--
-- 資料表結構 `standard`
--

CREATE TABLE `standard` (
  `id` int(11) NOT NULL,
  `year` int(11) DEFAULT NULL,
  `link` text COLLATE utf8mb4_unicode_ci
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- 資料表的匯出資料 `standard`
--

INSERT INTO `standard` (`id`, `year`, `link`) VALUES
(1, 108, 'http://reg.acad.ncku.edu.tw/app/index.php?Action=downloadfile&file=WVhSMFlXTm9MelUxTDNCMFlWOHhNVFV6TmpSZk1qSTBNekkwTWw4M01UVTVOQzV3WkdZPQ==&fname=DGGGROTSYWQO41XX50LKSWHGB030WTLOKLB0XSXSA1ZTXWTSZWUSYSDGLOLKFGOKSSWWDH15A40405JG34MOTSRL34B0ICMKA1YTXWTSWSEC30QKUS54WXFCMKPOCDNLDGA0SW14RKJG35GC1434GG10LP51QPSWA0DCHCA034OKSTUSIC44GD254410RKGDVWXS543520ROQOHCQPUX04QPDCMKJCB4YSGGKLQKYWWW0101VSTWWTHGDCTW25LKFGB0UW10GGFDA0VSKPNO1145');

-- --------------------------------------------------------

--
-- 資料表結構 `users`
--

CREATE TABLE `users` (
  `id` int(10) UNSIGNED NOT NULL,
  `name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `email` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `password` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `remember_token` text COLLATE utf8mb4_unicode_ci,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- 資料表的匯出資料 `users`
--

INSERT INTO `users` (`id`, `name`, `email`, `password`, `remember_token`, `created_at`, `updated_at`) VALUES
(1, 'nckutrans', 'nckutrans@gmail.com', '$2y$10$7qD3k4wqkL.UNsKBi6I7dupPeVKwHZwn9RdLcptzylLvkkuYOr3M.', 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL25ja3VzdHVkeS5jb20vYXBpL3Bvc3QvdXNlci9sb2dpbiIsImlhdCI6MTYzMDkzMzI4OCwiZXhwIjoxNjMwOTM2ODg4LCJuYmYiOjE2MzA5MzMyODgsImp0aSI6ImV6T3hSd0pld0ZLNjMyNmsiLCJzdWIiOjEsInBydiI6Ijg3ZTBhZjFlZjlmZDE1ODEyZmRlYzk3MTUzYTE0ZTBiMDQ3NTQ2YWEifQ.I4AWJTFTPpvLlBi14BJWx1IbtJQzo9ecvTmWX5xBxzo', '2019-03-14 14:59:47', '2021-09-06 13:01:28'),
(2, 'nckustudyAdmin', 'nckustudy@gmail.com', '$2y$10$bkTsc7HzbU/QbP.sne8d3.eIjK.CyendpscXP7QejsJkjBGwtHFXa', 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL25ja3VzdHVkeS5jb20vYXBpL3Bvc3QvdXNlci9sb2dpbiIsImlhdCI6MTYzMTA1OTczNiwiZXhwIjoxNjMxMDYzMzM2LCJuYmYiOjE2MzEwNTk3MzYsImp0aSI6Ikd1RDRJc2g4U3JBOXN0UDkiLCJzdWIiOjIsInBydiI6Ijg3ZTBhZjFlZjlmZDE1ODEyZmRlYzk3MTUzYTE0ZTBiMDQ3NTQ2YWEifQ.TF6s3IfKyKadnTkvOO4C2v4fKc414fveeCVTpEvGAvs', '2021-09-02 13:03:29', '2021-09-08 00:08:56');

--
-- 資料表索引 `college`
--
ALTER TABLE `college`
  ADD PRIMARY KEY (`id`);

--
-- 資料表索引 `department`
--
ALTER TABLE `department`
  ADD PRIMARY KEY (`id`);

--
-- 資料表索引 `major`
--
ALTER TABLE `major`
  ADD PRIMARY KEY (`id`);

--
-- 資料表索引 `major_qa`
--
ALTER TABLE `major_qa`
  ADD PRIMARY KEY (`id`);

--
-- 資料表索引 `migrations`
--
ALTER TABLE `migrations`
  ADD PRIMARY KEY (`id`);

--
-- 資料表索引 `standard`
--
ALTER TABLE `standard`
  ADD PRIMARY KEY (`id`);

--
-- 資料表索引 `users`
--
ALTER TABLE `users`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `users_email_unique` (`email`);

--
-- 在匯出的資料表使用 AUTO_INCREMENT
--

--
-- 使用資料表 AUTO_INCREMENT `college`
--
ALTER TABLE `college`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;
--
-- 使用資料表 AUTO_INCREMENT `department`
--
ALTER TABLE `department`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=47;
--
-- 使用資料表 AUTO_INCREMENT `major`
--
ALTER TABLE `major`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=135;
--
-- 使用資料表 AUTO_INCREMENT `major_qa`
--
ALTER TABLE `major_qa`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=11;
--
-- 使用資料表 AUTO_INCREMENT `migrations`
--
ALTER TABLE `migrations`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT;
--
-- 使用資料表 AUTO_INCREMENT `standard`
--
ALTER TABLE `standard`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=2;
--
-- 使用資料表 AUTO_INCREMENT `users`
--
ALTER TABLE `users`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

```
![](https://i.imgur.com/MTgki5W.png)

## 【2】安裝composer
https://getcomposer.org/download/
windows系統請重新開機
## 【3】安裝node.js LTS
https://nodejs.org/zh-tw/download/
windows系統請重新開機

## 【4】安裝git
### 安裝
https://git-scm.com/downloads
### 設定
https://git-scm.com/book/zh-tw/v2/%E9%96%8B%E5%A7%8B-%E5%88%9D%E6%AC%A1%E8%A8%AD%E5%AE%9A-Git

## 【5】專案設定
### 5-1. 下載專案
https://github.com/JiaAnTW/NCKU_Trans
![](https://i.imgur.com/gThzdiR.png)
### 5-2. 安裝php相關套件
```
composer install
```
### 備註
如果出現以下訊息
```
In PackageManifest.php line 122:

  Undefined index: name


Script @php artisan package:discover handling the post-autoload-dump event returned with error code 1
```
請執行以下指令
```
composer self-update --1
```

### 5-3. 安裝node.js相關套件
```
npm i
```

### 5-4. 複製專案中的`.env.sample`，重新命名為`.env`後，把以下欄位`=`後改為在phpMyAdmin所設定的值
```
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
```
## 【6】開發
分別執行以下的指令後，網頁會運作在`http://127.0.0.1:8000`
### 後端
```
php artisan serve
```
第一次執行時可能會出現以下錯誤:
```
RuntimeException No application encryption key has been specified.
```
請執行以下指令後，再重新執行`php artisan serve`即可
```
php artisan key:generate
```
### 前端
```
npm run watch
```

## 【7】打包
```
npm run prod
```
## 常見問題
### Q: 打開`http://127.0.0.1:8000`一直轉圈圈?
請確認你使用的Apache和MySQL正在運作中，且MySQL執行於3306 port。以此教學為例，請確認xampp開啟中並將Apache和MySQL設為start。

