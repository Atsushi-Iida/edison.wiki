# 設定
http://edison-lab.jp/gettingstarted/edison-arduino/mac/
※両方のmicroUSBに接続することが味噌。J3につながっていないとusbserialは検出されない。

# ArduinoのSSHまわりの設定

Name:edison

Password:marimodesu

# Arduinoの設定

## mraaのインストール

echo "src mraa-upm http://iotdk.intel.com/repos/3.0/intelgalactic/opkg/i586" > /etc/opkg/mraa-upm.conf

opkg update

opkg install mraa

## expressのインストール

npm install express --save

npm install express-generator -g

express -e edison/


## 足りていないライブラリの自動追加

npm install npm-install-missing -g

npm-install-missing

## サーバー起動

DEBUG=edison:* npm start

## サーバーアクセス

http://192.168.1.6:3000/