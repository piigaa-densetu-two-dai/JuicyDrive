～～～ ObsoNETファームウェア ～～～

〇はじめに

ジューシードライブをObsoNET互換のイーサネット・アダプターにしてしまうファームウェアです。
InterNestor Lite(https://www.konamiman.com/msx/msx-e.html#inl2)を使用する事によりMSXをインターネット接続する事ができます。
別途、ASIX社AX88772/AX88772A/AX88772B/AX88772Cを使用したUSB2.0, 10/100Mbps対応イーサネットアダプターが必要です。

* 対応イーサネットアダプター{VID,PID}(ASIX社のドライバーを参考にしました。動かないものがあるかもしれません)
{ 0x0421, 0x772a }, /* ASIX AX88772A 10/100 */
{ 0x05ac, 0x1402 }, /* Apple USB Ethernet Adapter A1277 */
{ 0x07d1, 0x3c05 }, /* DLink DUB-E100B */
{ 0x0b95, 0x7720 }, /* ASIX AX88772 10/100 任天堂のWiiで動作するものはこれです */
{ 0x0b95, 0x772a }, /* ASIX AX88772A 10/100 */
{ 0x0b95, 0x772b }, /* ASIX AX88772B 10/100 */
{ 0x0b95, 0x7e2b }, /* Asus AX88772B 10/100 */
{ 0x0db0, 0xa877 }, /* ASIX AX88772A 10/100 */
{ 0x125e, 0x180d }, /* ASIX AX88772 10/100 */
{ 0x13b1, 0x0018 }, /* Linksys 200M */
{ 0x17ef, 0x7203 }, /* Lenovo AX88772B 10/100 */
{ 0x2001, 0x1a02 }, /* DLink DUB-E100 */
{ 0x2001, 0x3c05 }, /* DLink DUB-E100B */

AX88772シリーズは昔のUSB2.0, 10/100Mbps対応のアダプターで幅広く使われていたチップです。
USB3.0やギガビット対応のものはチップが違うので動きません。
AX88772D/AX88772Eはプロトコルが違うので動きません。

* 動作確認済デバイス
Planex UE-200TX-G { 0x0b95, 0x7720 }
Acer NC.23811.00A { 0x0b95, 0x772b }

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

2. obsonet_ax88772.binファイルの後ろに1で用意したzipファイルに含まれるbios13.romを連結する

unixのcatコマンドを使用する例
$ cat obsonet_ax88772.bin bios13.rom > firmware.bin

windowsのcopyコマンドを使用する例
>copy /b obsonet_ax88772.bin + bios13.rom firmware.bin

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

MiSTle FPGA Companion(https://github.com/MiSTle-Dev/FPGA-Companion)
ライセンス LICENSE-FPGA-Companion.txt

NetBSD(https://www.netbsd.org/) BSD-3-Clauseライセンスのソースコードのみを利用
ライセンス LICENSE-NetBSD.txt
