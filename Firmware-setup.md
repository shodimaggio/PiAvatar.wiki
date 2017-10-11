# MATLAB/Simulink 用PiZero のセットアップ

まずは、MATLAB/Simulink からPi Zero を利用できるようにシステムのセットアップをしましょう。なお、MATLAB R2016a ではPi Zero を正式にサポートしていません。

MATLAB R2016a ではRaspbian Wheezy をベースとしたrmware を配布しています。一方、Wheezy ではPi Zero 上でUSB 無線LAN 子機のドライバ(rt2800usb) がロードされない問題があります。

今年5 月リリースのRaspbian Jessie ならばこの問題がない上に、USB
ホストケーブルを経由して各種の設定ができます。そこで、今回はRaspbian Jessie をベースにrmware のセットアップを行います。

### Pi Zero rmware セットアップで必要なもの

MATLAB/Simulink とPi Zero のセットアップに必要なものは以下のとおりです。

* Pi Zero V1.3 
* ホストPC（64-bit Microsoft Windows もしくは64-bit Mac OS X）
* MATLAB/Simulink（今回は、R2016a を利用）
* USB ホストケーブル（電源用）
* USB 無線LAN 子機（Wi-Fi が利用できる環境）
* Raspbian Jessie を導入した4GB 以上のmicroSD カード

Raspbian Jessie は、Wi-Fi 接続設定が完了しているものとします。付録A の補足説明をご
参照ください。なお、PiAvatar 機体製作に必要なものは後ほど改めて表にまとめます。

## Pi Zero rmware セットアップの手順
以下では、MATLAB/Simulink へのRaspberry Pi ハードウェアサポートパッケージのインストール方法と同パッケージから制御するためのPi Zero の設定方法を解説します。

### MATLAB/Simulink へのサポートパッケージインストール

ホストPC にMATLAB/Simulink を準備してください。また、Raspberry Pi ハードウェアサポートパッケージのインストールを行ってください。以下に手順の一例を示します。

筆者はMATLAB R2016a にて動作を確認しました。

1. ホストPC 上でMATLAB を起動
1. サポートパッケージのインストール

コマンドウィンドウから以下のコマンドを実行

 >> supportPackageInstaller

1. アクションの選択：インターネットからインストール
1. サポートパッケージ対象を選択：Raspberry Pi
1. 以下のサポートパッケージをインストールに設定
* MATLAB Support Package for Raspberry Pi Hardware Ver 16.1.2
* Simulink Support Package for Raspberry Pi Hardwawre Ver 16.1.3
1. MathWorks アカウントへのログイン
1. ライセンス契約事項を確認し「承諾」
1. インストーラの指示に従い「インストール」開始

サポートパッケージのダウンロードとインストールには時間がかかります。気長に待ちま
しょう。

Firmware 更新の手前でインストール作業を一旦キャンセルして下さい。

Pi Zero Firrmware のセットアップ仕上げ

では次に、Pi Zero のFirmware のセットアップ手順を示しましょう。Pi Zero はWi-Fi 設定が完了しており、ホストPC からもSSH 接続が可能なものとします。図のようにケーブル類を接続します。ホストPC からPi Zero にPuTTY などでSSH 接続しターミナル上で、図の一連のコマンドを実行して下さい。

### Pi Zero rmware のセットアップの確認

実行後、セットアップが上手くできているか確かめるために、ホストPC 上MATLAB の
コマンドウィンドウ上で

 >> mypi = raspi('xxx.xxx.xxx.xxx','pi','raspberry')

を実行してください。\xxx.xxx.xxx.xxx" 部分は実際のPi Zero のIP アドレスを指定します。第2、第3 引数はそれぞれPi Zero 上のID とPassword です。実行後、ツールのインストールが開始されます。気長に待ちます。

長いメッセージの最後に、

 mypi =
 raspi のプロパティ:
 DeviceAddress: xxx.xxx.xxx.xxx
 Port: 18730
 BoardName: Raspberry Pi Model B+
 AvailableLEDs: {'led0'}
 AvailableDigitalPins: [4,5,6,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27]
 AvailableSPIChannels: {'CE0','CE1'}
 AvailableI2CBuses: {'i2c-1'}
 AvailableWebcams: {}
 I2CBusSpeed: 0
 Supported peripherals

のように表示されれば成功です。Pi Zero は、\Model B+" と認識されるようです。