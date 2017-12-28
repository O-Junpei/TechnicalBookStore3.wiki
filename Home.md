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