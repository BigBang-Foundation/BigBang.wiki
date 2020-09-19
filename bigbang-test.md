# 接入测试网

## 编译分支
使用fork-check-test分支  
切换到指定分支后编译出可执行文件  
```
git clone https://github.com/BigBang-Foundation/BigBang.git
cd  BigBang
git checkout  fork-check-test
./INSTALL.sh testnet
```   
详细步骤请参考 [获得源码](https://github.com/BigBang-Foundation/BigBang/wiki/Source-Installation)  

## 配置文件
bigbang.conf
```
listen4
statdata
logfilesize=200
connect=18.182.192.156:9903
connect=18.138.93.175:9903
dbpallowip=*
prcallpwip=*
```
想获得测试币请联系社区