# PowerPlatform-PowerApps-PowerAutomate-Circulation-Management-Exchange-Equipment

Exchange の会議室と備品の予約状況を表示する、Power Apps のアプリです。会議室と備品には、Exchange のリソースメールボックスを使います。

![予約状況の画面](Images/App/GetSchedulesApp03.png)

## 構成

| 種類 | 名前 | 内容 |
| :--- | :--- | :--- |
| キャンバスアプリ | Todoroki | 予約状況の表示と、会議の招集 |
| フロー | GetRooms | 会議室の一覧を取得する |
| フロー | GetEquipments | 備品の一覧を取得する |
| フロー | GetSchedules | 予約状況を取得する |
| フロー | GetEvents | グループの予定を取得する。アプリでは使用しない |
| 環境変数 | 備品の検索語 (`yaa_todoroki_equipmentkeyword`) | 備品のメールボックスを探す検索語。既定値は `equipment` |

## 導入

### 前提条件

- 会議室のメールボックスが、Exchange のルームリストに登録されていること。[PowerShell/roomlist.ps1](PowerShell/roomlist.ps1) を実行すると、すべての会議室を登録したルームリストを作成できます。
- 備品のメールボックスの表示名かメールアドレスが、同じ語で始まること。

### 手順

1. [Solutions/Todoroki_1_1_0_0.zip](Solutions/Todoroki_1_1_0_0.zip) を Power Apps の [ソリューション] でインポートします。
2. Office 365 Outlook、Office 365 ユーザー、Office 365 グループの接続を指定します。Office 365 グループの接続は、`GetEvents` だけが使用します。
3. 備品のメールボックスが `equipment` で始まらない場合は、環境変数 `備品の検索語` の値を変更します。
4. フロー `GetRooms`、`GetEquipments`、`GetSchedules` がオンになっていることを確認します。
5. アプリ `Todoroki` を開き、接続の使用を許可します。

### 1.0.0.1 を使用していた場合

1.0.0.1 のパッケージには、フローを呼び出せる署名付き URL が含まれていました。このパッケージは Git の履歴に残っています。1.0.0.1 をインポートした環境では、フローを作成し直すか、オフにしてください。

## 使い方

1. [会議室] と [備品] で、表示する対象を選択します。
2. [予約状況を表示] を選択します。9:00 から 24 時間の予約状況が、1 時間ごとに表示されます。
3. 日付を変えるときは、[前日]、[翌日]、[今日] か、カレンダーを使います。

| 表示 | 意味 |
| :--- | :--- |
| 文字なし | 空き |
| 仮 | 仮の予定 |
| 予 | 予定あり |
| 外 | 外出中 |
| 他 | 別の場所で作業 |

- 先頭の行には、自分の予約状況が表示されます。
- 予約状況を取得できない対象には、理由が表示されます。
- 会議室や備品を追加したときは、[会議室・備品を再取得] を選択します。
- [会議を招集する] を選択すると、出席者と時刻を選んで会議を招集できます。

## ファイル

| パス | 内容 |
| :--- | :--- |
| `Solutions/Todoroki_1_1_0_0.zip` | ソリューション |
| `Solutions/src` | ソリューションを展開したソース |
| `PowerShell/roomlist.ps1` | ルームリストを作成するスクリプト |
| `GraphApi/availabilityView.txt` | 予約状況の値の意味 |
| `Images/App/GetSchedulesApp03.png` | 1.1.0.0 の画面 |
| `Images` のほかの画像 | 1.0.0.1 の画面とフロー |

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
