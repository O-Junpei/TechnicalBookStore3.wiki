### 環境構築　for mac
ターミナルにこのコード打ち込む (https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/mac.md)

`mkdir -p ~/Documents/Arduino/hardware/espressif && \
cd ~/Documents/Arduino/hardware/espressif && \
git clone https://github.com/espressif/arduino-esp32.git esp32 && \
cd esp32 && \
git submodule update --init --recursive && \
cd tools && \
python get.py`