## Editing the SOCKS Proxy Settings
1. Exit all running instances of Chrome.
2. In the terminal (unless you're using [Windows](http://github.com/jkguiang/AutoDQM/wiki/Using-AutoDQM:-Chrome#windows)), enter the following command to launch a new window of Chrome with the correct SOCKS Proxy settings:
###### Mac OS X
```
>>> /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --proxy-server="socks5://localhost:1080" --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"
```
###### Linux
```
>>> google-chrome --proxy-server="socks5://localhost:1080" --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"
```
###### Windows
1. If you don't already have a shortcut to Chrome on your desktop, navigate to `chrome.exe` wherever Chrome is located in your computer (likely location: `C:\Program Files (x86)\Google\Chrome\Application`). Then, right click on the executable and create a shortcut.
2. 