# PiAvatar wiki へようこそ!

順次、もう少し詳しい情報を追加していきたいと思います。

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

- [20cm以下の床下をらくらく点検!　 Piカメラ偵察ローバ，村松 正吾，CQ出版社，トランジスタ技術，Vol.53，No.12， pp.49-66，2016年12月](http://shop.cqpub.co.jp/hanbai/books/MTR/MTR201612.html)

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

- [20cm以下の床下をらくらく点検!　 Piカメラ偵察ローバ，村松 正吾，CQ出版社，トランジスタ技術，Vol.53，No.12， pp.49-66，2016年12月](http://shop.cqpub.co.jp/hanbai/books/MTR/MTR201612.html)

## Raspberry Pi Zero/Zero W ファームウェアセットアップ

- [**MATLAB R2018a よりRasPi Zero W が正式にサポートされました！**](https://www.mathworks.com/help/supportpkg/raspberrypi/ug/connect-raspberry-pi-zero-w-to-an-ethernet-network-over-usb.html)

### R2018a 以降
- [ターゲットアップデーター](https://www.mathworks.com/matlabcentral/answers/uploaded_files/5422/Raspberry%20Pi%20Firmware%20Upgrade%20Guide.pdf)

### R2017a/b（MATLAB/Simulinkセットアップ手順概要より ）
1. MATLAB(R2017a/b)ハードウェアサポートパッケージセットアップ 
1. インストーラーを起動
    * `≫ supportPackageInstaller”`
1. Raspberry Pi を選択（MATLAB/Simulink）
1. ファームウェア更新の手前で作業をキャンセル

### ファームウェアセットアップ手順
1. Raspbian イメージの準備
    * Raspbian ([Jessie-lite](http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian_lite/images/raspbian_lite-2017-07-05/))イメージをmicroSDに書込み
    * [Raspbian Installation Guide](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)
1. SSH有効化
    * `$ sudo touch /boot/ssh`
1. Wi-Fi接続
    * `$ cd /etc/wpa_supplicant`
    * `$ sudo chmod 666 wpa_supplicant.conf`
    * `$ sudo wpa_passphrase \`
    * `[SSID] [Passphrase] >> wpa_supplicant.conf`
    * `$ sudo chmod 600 wpa_supplicant.conf`
1. Camera, SPI, I2C有効化
    * `$ sudo raspi-config`
    * 5 Interfacing Options
        * P1 Camera
        * P4 SPI
        * P5 I2C
    * reboot
1. パッケージインストール(apt-get install)
    * `$ sudo apt-get install \`
    * `libsdl1.2-dev alsa-utils espeak i2c-tools libi2c-dev \`
    * `ssmtp ntpdate git-core v4l-utils cmake sense-hat`
    * `$ sudo apt-get autoremove`
1. DNS逆引き無効化
    * `$ cd /home/pi`
    * `$ cp /etc/ssh/sshd_config /home/pi/sshd_config.new`
    * `$ echo -e \`
    * `"\\n\\n# Turn off reverse DNS lookup\\nUseDNS no\\n" \`
    * `>> /home/pi/sshd_config.new`
    * `$ sudo mv /home/pi/sshd_config.new /etc/ssh/sshd_config`
    * `$ echo -e "\\ni2c-bcm2708\\ni2c-dev" | sudo tee -a /etc/modules`
    * `$ echo -e "\\nbcm2835-v4l2\\ni2c-dev" | sudo tee -a /etc/modules`
1. [WiringPi](http://wiringpi.com/)をインストール([※カーネル4.9系問題](https://github.com/WiringPi/WiringPi-Python/issues/47#issuecomment-310906969))
    * `$ sudo mkdir -p /opt/wiringPi`
    * `$ sudo chown pi /opt/wiringPi`
    * `$ git clone git://git.drogon.net/wiringPi /opt/wiringPi`
    * `$ cd /opt/wiringPi; git pull origin`
    * `$ cd /opt/wiringPi; ./build`
    * `$ sudo chown root /opt/wiringPi`
    * `$ git clone --recursive https://github.com/neuralpi/WiringPi-Python.git`
    * `$ cd WiringPi-Python/WiringPi`
    * `$ wget https://raw.githubusercontent.com/neuralassembly/raspi/master/wp-pwm-warning.patch`
    * `$ patch -p2 -i wp-pwm-warning.patch`
    * `$ sudo ./build`
    * `$ cd ..`
    * `$ sudo apt-get install swig python-pip python3-pip`
    * `$ swig2.0 -python wiringpi.i`
    * `$ sudo python setup.py install`
    * `$ sudo python3 setup.py install`
1. [PIGPIO](http://abyz.me.uk/rpi/pigpio/index.html)をインストール
    * `$ sudo apt-get install pigpio`
1. [ROS](http://wiki.ros.org/kinetic/Installation/Source
) Kineticをインストール
    * Generic (pip)の手順をフォロー
        * `$ sudo pip install -U rosdep rosinstall_generator wstool rosinstall`
        * `$ sudo rosdep init`
        * `$ rosdep update`
   * catkin ワークスペースの作成
        * `$ mkdir ~/ros_catkin_ws`
        * `$ cd ~/ros_catkin_ws`
   * ROS-Comm(Bare Bones)の設定
        * `$ rosinstall_generator ros_comm --rosdistro kinetic --deps --wet-only --tar > kinetic-ros_comm-wet.rosinstall`
        * `$ wstool init -j8 src kinetic-ros_comm-wet.rosinstall`
    * 依存の解消
        * `$ rosdep install --from-paths src --ignore-src --rosdistro kinetic -y`
    * catkin_make_isolated の呼出し
        * `./src/catkin/bin/catkin_make_isolated  --install-space /opt/ros/kinetic --install -DCMAKE_BUILD_TYPE=Release
`
    * 設定の反映
        * `$ source /opt/ros/kinetic/setup.bash`

### 参考資料
Raspberry Pi Zero/Zero WのWi-Fi設定等については以下を参考にしてください。

- 三ツ木祐介：○得特集１「IoTの切り札！小型1000円Wi-Fiラズパイ上陸」インタフェース  pp.107-112, 2017年10月， CQ出版

MATLAB/Simulink 用のファームウェアセットアップについては以下の記事を参考にしてください。ただし、ROS Kineticインストールについては記載されていません。

- 村松正吾：「20cm以下の床下をらくらく点検!　 Piカメラ偵察ローバ」，トランジスタ技術，pp.49-66，2016年12月，CQ出版社

ROS Kinetic のインストールについては以下のサイトの Generic (pip)を参照してください。

- [Kinetic/Installation](http://wiki.ros.org/kinetic/Installation/Source)