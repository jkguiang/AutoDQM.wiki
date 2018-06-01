## Editing the SOCKS Proxy Settings
1. Exit all running instances of Chrome.
2. In the terminal, enter the following command to launch a new window of Chrome with the correct SOCKS Proxy settings:
###### Mac OS X
```
>>> /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --proxy-server="socks5://localhost:1080" --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"
```
###### Linux
```
>>> google-chrome --proxy-server="socks5://localhost:1080" --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"
```