# Wifi 接続

大学ドキュメント: http://www.mrcl.dendai.ac.jp/soe/sm05/index.html

学内で使える無線 LAN ネットワーク

|SSID|認証|備考|
|---|---|---|
|TDU_MRCL_WLAN|[ここ](https://info.ntwk.dendai.ac.jp/wiki/index.php?WaveLAN#a65e0f71)で鍵発行|ブラウザ認証が必要😫|
|TDU_MRCL_WLAN_DOT1X|学籍番号/パスワード||
|eduroam|学籍番号/パスワード|他大学でも使えるネットワーク|

※ TDU_MRCL_GUEST: **来客用**


### ネットワーク接続先の優先順位
`システム環境設定 > ネットワーク > 詳細...` から変えられます。
![network](https://cloud.githubusercontent.com/assets/2284908/25062779/b59beabe-220e-11e7-8c33-6ae9695a2f3a.png)



# プリンター設定

大学ドキュメント: http://www.mrcl.dendai.ac.jp/soe/sm18/index.html

* カラープリンター、カラープロッター(大判用)がある
* カラープリンタードライバーは[ここ(ApeosPort-IV C2275)](https://www.fujixerox.co.jp/download/apeosport/5_c7780/mac1010/prt/)
* カラープロッタードライバーは [ここ(HP Designjet T790ps 44inch)](http://h20566.www2.hp.com/hpsc/swd/public/readIndex?sp4ts.oid=5053938&lang=ja-jp&cc=jp)

![add](https://cloud.githubusercontent.com/assets/2284908/25063470/01d27d38-2220-11e7-8968-c3b8d21b5689.png)

※ ドキュメントではドライバ選択で "FX ApeosPort-IV C2275 v..." を選ぶように書かれているが、2017年現在 (Mac OS 10.12.4) ドライバ名が「FX Print Driver for Mac OS X v1.5」表示されている？

* URL
  * ポイント印刷: `smb://tprtsvr01.prt.ms.dendai.ac.jp/Printer_1`
  * 厳禁印刷　　: `smb://tprtsvr01.prt.ms.dendai.ac.jp/Cash_Printer_1`


印刷時手順
1. プリント実行
2. 認証ウィンドウ
  * User: `term;学籍番号` (ex. `term;12fi999` など
  * Pass: パスワード
3. プリンタに行って出力操作

[→プリンタースポット](/Chart Sheet)

TODO: カラープロッタ手順

# NAS利用設定

概要
* nas002 授業フォルダ(講義資料、課題提出先)
* nas001 ユーザホームフォルダ(学生用自由ストレージ、スキャナ利用時のデータ保存先)

設定
* Finder で ⌘+K


||URL|
|---|---|
|ユーザホームフォルダ|smb://nas001.term.usmc.dendai.ac.jp/home/student/`[入学年度]`/`[学籍番号]`|
|授業フォルダ|smb://nas002.term.usmc.dendai.ac.jp/|

よく使うディレクトリはパスを全部入力して左の[+]ボタンでブックマークしておくと、一発でアクセスできるので楽
(ex. `smb://nas002.term.usmc.dendai.ac.jp/授業用ワークスペース/千住キャンパス/前期/未来科学部/②情報メディア学科`

大学ドキュメント: http://www.mrcl.dendai.ac.jp/soe/sm02/MacOSX_folder_access_guide.pdf

ユーザ

# ユーザ端末
PC教室(1号館4階)が7部屋あり自由開放されています。(授業で使われていることもあります。)


ユーザ端末: http://www.mrcl.dendai.ac.jp/soe/sm02/index.html
