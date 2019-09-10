### 1. Download Cygwin: https://cygwin.com/install.html
### 2. Run the Cygwin installer up to "Package Selection":

[![](http://i.imgur.com/IfIUVuCm.png)](http://i.imgur.com/IfIUVuC.png)
[![](http://i.imgur.com/h5IAgbmm.png)](http://i.imgur.com/h5IAgbm.png)
[![](http://i.imgur.com/ByCTIOzm.png)](http://i.imgur.com/ByCTIOz.png)
[![](http://i.imgur.com/HdIIpMDm.png)](http://i.imgur.com/HdIIpMD.png)
[![](http://i.imgur.com/0GIHspFm.png)](http://i.imgur.com/0GIHspF.png)
[![](http://i.imgur.com/eWoFOvdm.png)](http://i.imgur.com/eWoFOvd.png)

### 3. Select `Bin?` packages:

  * `make`
  * `unzip`
  * `git`
  * `imagemagick`
  * `wget`
  * `zip`
  * `tar` (should be installed already)

![](http://i.imgur.com/fliJeTQ.png)

### 4. Install the sucker:

[![](http://i.imgur.com/PKPc20vm.png)](http://i.imgur.com/PKPc20v.png)
[![](http://i.imgur.com/ayFopGzm.png)](http://i.imgur.com/ayFopGz.png)
[![](http://i.imgur.com/C6J81Nom.png)](http://i.imgur.com/C6J81No.png)

### 5. Start cygwin up and install LÖVE:

```bash
$ mkdir love && cd love

$ wget https://bitbucket.org/rude/love/downloads/love-0.10.2-win32.zip
--2017-04-11 11:42:21--  https://bitbucket.org/rude/love/downloads/love-0.10.2-win32.zip
[... snip ...]
Length: 2744002 (2.6M) [application/zip]
Saving to: ‘love-0.10.2-win32.zip’

love-0.10.2-win32.zip        100%[=============================================>]   2.62M  1.87MB/s    in 1.4s

2017-04-11 11:42:23 (1.87 MB/s) - ‘love-0.10.2-win32.zip’ saved [2744002/2744002]

$ unzip love-0.10.2-win32.zip
Archive:  love-0.10.2-win32.zip
  inflating: love-0.10.2-win32/changes.txt
  inflating: love-0.10.2-win32/game.ico
  inflating: love-0.10.2-win32/license.txt
  inflating: love-0.10.2-win32/love.dll
  inflating: love-0.10.2-win32/love.exe
  inflating: love-0.10.2-win32/love.ico
  inflating: love-0.10.2-win32/lovec.exe
  inflating: love-0.10.2-win32/lua51.dll
  inflating: love-0.10.2-win32/mpg123.dll
  inflating: love-0.10.2-win32/msvcp120.dll
  inflating: love-0.10.2-win32/msvcr120.dll
  inflating: love-0.10.2-win32/OpenAL32.dll
  inflating: love-0.10.2-win32/readme.txt
  inflating: love-0.10.2-win32/SDL2.dll

$ ln -s ~/love/love-0.10.2-win64/love.exe /usr/bin/love

$ love --version
LOVE 0.10.2 (Super Toast)
```

$ cygcheck -c
will show you what packages are installed - good for double checking.

### 6. You should now have the minimal *nix environment to [run from source](Run-from-source).

Fixed and updated see [link](https://docs.google.com/document/d/104igiaZupLUfBc_NVqZQpdvbli663CN7t10Z8z2QISE/edit?usp=sharing).