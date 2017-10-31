# PiAvatar wiki へようこそ!

## 機体（ハードウェア）の概要

PiAvatar 機体は、

* 小型コンピュータ（Raspberry Pi Zero）
* カメラ（Raspberry Pi Camera）
* 無線LAN 子機
* 拡張ボード
* 機体ベースおよび駆動部
* 電源ユニット

から構成される手のひらサイズの小型ロボットです。

回路図については以下の記事を参考にしてください。

- 20cm以下の床下をらくらく点検!　 Piカメラ偵察ローバ，村松 正吾，CQ出版社，トランジスタ技術，Vol.53，No.12， pp.49-66，2016年12月

## アプリ（ソフトウェア）の概要

<!--
アプリケーション・ソフト（以下、PiAvatar アプリ）の画面のキャプチャ写真を図7 に示します。
-->

PiAvatar アプリは、

* PiAvatarApp.fig（GUIDE で作成したレイアウトファイル）
* PiAvatarApp.m （GUIDE が生成したコードファイル)
* PiAvatar.m (MATLAB System object ファイル）
* AccelGraph.m (MATLAB System object ファイル）

から構成されます。なお、本稿で紹介するプログラムはMATLAB R2017a 上で動作を確認しました。
オプションとして、

* Image Processing Toolbox
* Computer Vision System Toolbox
* Simulink

を用意することをお薦めします。

コードについては以下の記事を参考にしてください。

- 20cm以下の床下をらくらく点検!　 Piカメラ偵察ローバ，村松 正吾，CQ出版社，トランジスタ技術，Vol.53，No.12， pp.49-66，2016年12月


## Raspberry Pi Zero/Zero W ファームウェアセットアップ

Raspberry Pi Zero/Zero WのWi-Fi設定等については以下を参考にしてください。

- 三ツ木祐介：○得特集１「IoTの切り札！小型1000円Wi-Fiラズパイ上陸」インタフェース  pp.107-112, 2017年10月， CQ出版

MATLAB/Simulink 用のファームウェアセットアップについては以下の記事を参考にしてください。ただし、ROS Kineticインストールについては記載されていません。

- 村松正吾：「20cm以下の床下をらくらく点検!　 Piカメラ偵察ローバ」，トランジスタ技術，pp.49-66，2016年12月，CQ出版社

ROS Kinetic のインストールについては以下のサイトの Generic (pip)を参照してください。

- [Kinetic/Installation](http://wiki.ros.org/kinetic/Installation/Source)
