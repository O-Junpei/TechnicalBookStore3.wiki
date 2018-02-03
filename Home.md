## はじめに
「ESP-WROOM-32で始めるIOT-Felicaでらくらく出退勤管理-」をお手にとって頂き、ありがとうございます。
本書ではESP社のWroom-32を使ってウェブアプリケーションと連動したIoTグッツを開発する方法をご紹介します。

### 対象
本書はArduinoでLチカをやったことあるけど、Iotは初めての人。IoTに興味があるWeb系のエンジニアの方を対象としています。

## タイムカードを組み立てる

### 用意する部品

タイムカードの組み立てにはこれらの部品が別途必要です。
* ESPr® Developer 32 ([https://www.switch-science.com/catalog/3210/](https://www.switch-science.com/catalog/3210/))
* FeliCa リーダー・ライター RC-S620S ([https://www.switch-science.com/catalog/353/](https://www.switch-science.com/catalog/353/))
* FeliCa RC-S620S/RC-S730 ピッチ変換基板のセット(フラットケーブル付き) ([https://www.switch-science.com/catalog/1029/](https://www.switch-science.com/catalog/1029/))
* SparkFun マイクロSDカードスロット・ピッチ変換基板 ([https://www.switch-science.com/catalog/36/](https://www.switch-science.com/catalog/36/))
* 圧電スピーカー ([https://www.switch-science.com/catalog/472/](https://www.switch-science.com/catalog/472/))
* カーボン抵抗（炭素皮膜抵抗）１／４Ｗ　１０ｋΩ（１００本入）([http://akizukidenshi.com/catalog/g/gR-25103/](http://akizukidenshi.com/catalog/g/gR-25103/))
* 基板用スライドスイッチ　ＳＳ－１２Ｄ００－Ｇ５ ×2([hhttp://akizukidenshi.com/catalog/g/gP-08790/](http://akizukidenshi.com/catalog/g/gP-08790/))
* 分割ロングピンソケット　１ｘ４２　（４２Ｐ）×2 ([http://akizukidenshi.com/catalog/g/gC-05779/](http://akizukidenshi.com/catalog/g/gC-05779/))

以下のねじ類は他のものでも構いません
* 六角両メネジ　ＦＢ３－３０×4 ([http://akizukidenshi.com/catalog/g/gP-07316/](http://akizukidenshi.com/catalog/g/gP-07316/))
* 六角オネジ・メネジ　Ｍ３－１０－４×4 ([http://akizukidenshi.com/catalog/g/gP-08164/](http://akizukidenshi.com/catalog/g/gP-08164/))
* なべ小ねじ（＋）　Ｍ３×６　（１０個入） ([http://akizukidenshi.com/catalog/g/gP-10245/](http://akizukidenshi.com/catalog/g/gP-10245/))
* なべ小ねじ（＋）　Ｍ２．６×５　（１００個入）([http://akizukidenshi.com/catalog/g/gP-07324/](http://akizukidenshi.com/catalog/g/gP-07324/))
* なべ小ねじ（＋）　Ｍ２．６×５　（１００個入）([http://akizukidenshi.com/catalog/g/gP-07324/](http://akizukidenshi.com/catalog/g/gP-07324/))
* 六角ナット　Ｍ２．６×０．４５　（１００個入）([http://akizukidenshi.com/catalog/g/gP-11522/](http://akizukidenshi.com/catalog/g/gP-11522/))

### 組み立て
完成図を基に基板に上記部品をはんだ付けして組み立てます。
2枚目の図のように、[基板]->[ピンソケット(メス)]->[ピンヘッダー(オス)]->[ESP or SD or Felicaピッチ変換基板]となるように半田付けをしてください。
![image](https://github.com/O-Junpei/TechnicalBookStore3/blob/master/documents/images/hardware/0.jpg)
一枚目を右側から見た図
![image](https://github.com/O-Junpei/TechnicalBookStore3/blob/master/documents/images/hardware/2.png)
![image](https://github.com/O-Junpei/TechnicalBookStore3/blob/master/documents/images/hardware/1.jpg)
## ESPr-32にプログラムを書き込む

## 環境構築

### ArduinoIDEのダウンロード
[https://www.arduino.cc/en/main/software](https://www.arduino.cc/en/main/software)　より、Arduino用のIDEの最新版をダウンロードします。

### ArduinoIDEでESPr-32を使えるようにする

ArduinoIDEのコンソールに以下のコマンドを入力し、ArduinoIDEからESPr-32へプログラムを書き込めるようにします。
この記事([https://qiita.com/suigin/items/dcf704c05e98a00acae8](https://qiita.com/suigin/items/dcf704c05e98a00acae8))がわかりやすいので、参考にしてみてください。

`mkdir -p ~/Documents/Arduino/hardware/espressif && \
cd ~/Documents/Arduino/hardware/espressif && \
git clone https://github.com/espressif/arduino-esp32.git esp32 && \
cd esp32 && \
git submodule update --init --recursive && \
cd tools && \
python get.py`

コマンドの元ネタはこちら
 (https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/mac.md)

### Felicaボード(RCS620S)を使うためのライブラリを準備する
Arduino向けRC-S620/S制御ライブラリ」ダウンロードページ([http://blog.felicalauncher.com/sdk_for_air/?page_id=2699](http://blog.felicalauncher.com/sdk_for_air/?page_id=2699))からRCS620Sのライブラリをダウンロードします。

ダウンロードしたライブラリを解凍し、Arduinoのlibrariesフォルダの中に入れます。(win10ならPC->ドキュメント->Arduino->libraries、MacならArduino->librariesがデフォルトです。環境によっては少し変わります。)

このライブラリは少し古いので、ライブラリの中のRCS620S.cppファイルを少し修正します。
9行目の
`#include "Wprogram.h"`　を以下のように変更してください。

`#if defined(ARDUINO) && ARDUINO >= 100`
`  #include "Arduino.h"`
`#else`
`  #include "WProgram.h"`
`  #include <pins_arduino.h>`
`#endif`

## ハードにプログラムを書き込む
リポジトリのespフォルダの中のesp.inoを開き、変数のssidとpasswordを環境に合わせて変更します。
ライブラリや設定などに問題なければコンパイルが通ります。
コンパイルが通ったら、ESPr-32に書き込みます。組み立てた基板のスイッチがRCS620SとESPr-32を切断する向きになっていることを確認します。(ESPr-32にはRXとTXの端子に何か繋がっているとプログラムを書き込むことができない。)

書き込みが無事終わったらスイッチを動かし、RCS620SとESPr-32を接続する。
RCS620SにFelicaカードを近づけ、効果音が鳴ったらハードは完成です！！

## サーバーサイドの実装
このタイムカードはFelicaのIDを取得し、サーバーにgetでIDを送信します。
今回は最低限の実装、Felicaのタッチをサーバー側で取得し、Lineに通知する仕組みを作ります。

### line notifyIDの取得
Line NotifyよりAPIKeyを取得します。([https://notify-bot.line.me/ja/](https://notify-bot.line.me/ja/))

![image](https://github.com/O-Junpei/TechnicalBookStore3/blob/master/documents/images/lineNotify/0.png)
![image](https://github.com/O-Junpei/TechnicalBookStore3/blob/master/documents/images/lineNotify/1.png)
![image](https://github.com/O-Junpei/TechnicalBookStore3/blob/master/documents/images/lineNotify/2.png)

リポジトリのnotification.phpのAPIKeyを取得したAPIKeyに置き換え、サーバーにアップロードします。
`ドメイン/ディレクトリ/notification.php?id=sm123`へブラウザからアクセスし、ラインに通知が行くことを確認します。
最後にEspr-32のプログラム、get先を変更して完成です！！
