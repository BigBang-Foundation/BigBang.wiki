## 交易发送方相关
### 私钥签名
 - 调用libsodium的crypto_sign_ed25519_detached签名算法
 - 签名字段共64位

### 普通模板签名
 - 签名字段分为两部分，`模板数据`+`签名`
 - 不同的模板，其数据和签名所用的地址都是不一样的:
   + fork模板: 模板数据是`redeem(33字节) + fork(32字节)`, 签名的地址是`redeem`
   + delegate模板: 模板数据是`delegate(32字节) + owner(33字节)`, 签名地址是`owner`
   + pow模板: 模板数据是`mint(32字节) + spend(33字节)`, 签名地址是`spend`
   + weighted和multisig多重签名模板: 模板数据是`required(1字节) + mapKeyWeight(8字节长度 + 每一对(key(32字节) + weight(1字节))`, 其中key-weight对的顺序是按key(uint256)从小到大排序的, 签名地址是`参与签名的所有key`. 多重签名详见: [[多重签名]]
   + payment电商模板: 模板数据是`business(33字节) + customer(33字节) + height_exec(4字节) + amount(8字节) + pledge(8字节) + height_end(4字节)`, 签名地址是`business`或`customer`
   + vote投票模板: 模板数据是`delegate(33字节) + owner(33字节)`, 签名地址是`owner`

### 特殊模板签名
   + exchange跨链模板: `模板数据`+`特殊数据`+`签名`. 其中模板数据是`spend_m(33字节) + spend_s(33字节) + height_m(4字节) + height_s(4字节) + fork_m(32字节) + fork_s(32字节)`, 特殊数据是`vector(sign_s)` + `vector(sign_m)`, 签名地址是`spend_m`或`spend_s`

### 模板嵌套签名

一般是其他模板的签名地址是多签模板. 规则是依然是`模板数据`+`签名`, 只是`签名`字段又是一个模板签名。即：`一级模板数据` + `二级模板数据` + `二级模板签名`

如果将来有更多嵌套的情况: `一级模板数据` + `二级模板数据` + ... + `N级模板数据` + `N级模板签名`

## 交易接收方相关

交易接收方，除了一些特殊模板，是不需要在签名字段记录数据的。需要记录交易接收方的模板在以下说明中：

#### vote模板

vchSig的前面66字节为sendTo地址的相关参数，这66字节的前33字节为delegate模板地址，后33字节为owner地址；
delegate模板地址：该地址为投票的目的地址，即向该地址投票；
owner地址：该地址是用户的赎回地址，即该交易的sendTo地址的TOKEN需要转出时，需要owner地址对应的私钥才可以转出；

解析算法:

```delphi
if sendTo是VOTE模板地址 then
vchSig的前66字节为sendTo是VOTE模板地址参数；
删除vchSig的前66字节；
endif
```

## 交易发送方相关

#### vote模板

vchSig中含有源地址的相关参数，包括delegate模板地址和owner地址，前33字节为delegate模板地址，后33字节为owner地址；
如果交易的sendTo为VOTE模板地址，则需要先解析sendTo的VOTE模板地址参数，再解析源地址的VOTE模板地址参数；

解析算法:

```delphi
if 源地址为VOTE模板地址 then
vchSig的前66字节为源VOTE模板地址参数；
endif
```

这些模板的数据需要记录在签名字段的最前部。

## 举例
### key address发送到key address
 vchSig: 64位的普通私钥签名

### key address发送到vote模板
 vchSig: `vote模板数据` + 64位的普通私钥签名

### vote模板发送到key address
 vchSig: `vote模板数据` + `vote模板签名`

### owner是多签的vote模板发送到key address
 vchSig: `vote模板数据` + `owner多签模板数据` + `owner的签名`

### owner是多签的vote1模板发送到vote2模板
 vchSig: `vote2模板数据` + `vote1模板数据` + `owner多签模板数据` + `owner的签名`

### exchange模板发送到vote模板
 vchSig: `vote模板数据` + `exchange模板数据` + `exchange特殊数据` + `exchange的签名`