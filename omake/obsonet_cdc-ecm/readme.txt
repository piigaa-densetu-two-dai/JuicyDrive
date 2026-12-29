～～～ ObsoNETファームウェア ～～～

〇はじめに

ジューシードライブをObsoNET互換のイーサネット・アダプターにしてしまうファームウェアです。
InterNestor Lite(https://www.konamiman.com/msx/msx-e.html#inl2)を使用する事によりMSXをインターネット接続する事ができます。
別途、CDC-ECM対応USBイーサネットアダプターが必要です。

* 対応USBイーサネットアダプター
以下のようなCDC-ECM対応コントローラーを使用したUSBイーサネットアダプター(メーカー資料を参考にしました)
Realtek RTL8152B
Realtek RTL8153B
Realtek RTL8156B
ASIX AX88772E
ASIX AX88179A
ASIX AX88179B
ASIX AX88279
ASIX AX88279A
※素のAX88179(無印)はCDC-ECM非対応です

現在製造されている安価なUSB3.0ギガビット対応アダプターの殆どが上記の何れかではないかと思います。
何年か経っているいるものは非対応のAX88179(無印)が使われている場合が多いので気を付けて下さい。

* 動作確認済デバイス
UGREEN CM199 USB-C 有線LANアダプター 1000Mbps (ASIX AX88179B) 要USBC->USBA変換
謎ブランド激安品 USB3.0 1000Mbps (Realtek RTL8153B)

〇基本的にObsoNET/ObsoNET2互換ですが以下の点が異なります。

1. BIOS書込み方法
ObsoNET: 専用DOSツールで書き込み
ジューシードライブ: USBケーブルを使用してPCから書き込み

2. フラッシュメモリ
ObsoNET: バンク切替機構があり16Kバイトを超えるフラッシュメモリ領域にアクセスすることが出来る
ジューシードライブ: アクセス可能なフラッシュメモリ領域はBIOS用の16Kバイトに限られる

3. LEDの機能
ObsoNET: LEDが2つありLINK状態とアクティブ状態を示す
ジューシードライブ: LEDが1つでLINK状態(LINK確立で点灯)と送受信(点滅)状態を示す

4. NE2000レジスターのレイアウト
ObsoNET: 0x7fe0-0x7fff, 0xbfe0-0xbfff(ミラー)
ジューシードライブ: 0x7fe0-0x7ffe, 0xffe0-0xfffe(書き込みオンリーのミラー) ミラーが0xffffに出ると拡張スロットで都合が悪いのでリセットレジスターのミラー範囲を1減らしています

5. ラントフレーム(64バイト未満の不正パケット)受信機能
ObsoNET: 有り
ジューシードライブ: 無し(ラントフレーム設定は無視されます)

6. 動作時にウェイトがかかる
元々半端でなく遅いのであまり影響は無いです。

何れにしても問題になる事は無いと思います。

〇ファームウェア＆BIOS書込み方法

1. BIOSファイルを用意する

ObsoNET2のページ(https://www.caro.su/msx/eth4msx.htm)からbios13on.zip(https://www.caro.su/msx/eth4msx/bios13on.zip)をダウンロードする。

2. obsonet_cdc-ecm.binファイルの後ろに1で用意したzipファイルに含まれるbios13.romを連結する

unixのcatコマンドを使用する例
$ cat obsonet_cdc-ecm.bin bios13.rom > firmware.bin

windowsのcopyコマンドを使用する例
>copy /b obsonet_cdc-ecm.bin + bios13.rom firmware.bin

3. uf2conv.exeを用いて2で作成したfirmware.binをuf2ファイルに変換します。

例: windowsコマンドプロンプト上で
uf2conv.exe firmware.bin firmware.uf2

uf2conv.exeはhttps://github.com/piigaa-densetu-two-dai/MSXpi/tree/main/uf2convにあります。

4. MSXに刺さっていない状態のジューシードライブをブートモードでPCに接続します。

ジューシードライブ裏面の穴から見えるBOOTSELボタンを押しながらPCとUSB接続して下さい。
接続が成功するとドライブが認識されます。

5. ジューシードライブに3で作成したfirmware.uf2ファイルを書き込みします。

4で認識されたドライブにfirmware.uf2をドラッグアンドドロップ(コピー)します。
コピーが完了するとドライブが見えなくなります。

6. 書込みが終わったらPCから外して完了

〇本ファームウェアは以下のソフトウェアのソースコードの一部を変更した上で利用しています。

MAME(https://www.mamedev.org/) BSD-3-Clauseライセンスのソースコードのみを利用
ライセンス LICENSE-MAME.txt
