### 步驟

編譯工具
```
sudo apt-get update
sudo apt-get install git make cmake gcc g++ doxygen python
```

opencc
```
git clone https://github.com/BYVoid/OpenCC.git
cd OpenCC
sudo make
sudo make install
```

opencc4php
```
sudo apt-get install php7.x-dev
git clone https://github.com/NauxLiu/opencc4php.git
cd opencc4php
phpize
./configure
make
make test
sudo make install
```
>如果你的OpenCC安裝目錄不在/usr或/usr/local，可在./configure時添加--with-opencc=[DIR]指定你的OpenCC目錄

建立 opencc.ini 檔案
```
cd /etc/php/7.x/mods-available
sudo vim opencc.ini
```

opencc.ini 內容
```
; configuration for php opencc module
; priority=20
extension=opencc.so
```

啟用 mod
```
sudo phpenmod opencc
```

範例
```
<?php
$od = opencc_open("s2twp.json"); //傳入配置文件名
$text = opencc_convert("我鼠標哪兒去了。", $od);
echo $text;
opencc_close($od);
```

輸出: `我滑鼠哪兒去了`

### 參考
- [[教學] 簡體繁體中文轉換套件OpenCC安裝教學 (Linux)](https://xenby.com/b/145-%E6%95%99%E5%AD%B8-%E7%B0%A1%E9%AB%94%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%E8%BD%89%E6%8F%9B%E5%A5%97%E4%BB%B6opencc%E5%AE%89%E8%A3%9D%E6%95%99%E5%AD%B8-linux)
- [nauxliu / opencc4php](https://github.com/nauxliu/opencc4php)
