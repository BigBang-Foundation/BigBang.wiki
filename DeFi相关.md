 - [创建DeFi分支](#创建DeFi分支)
 - [设置挖矿高度](#设置挖矿高度)
 - [DeFi绑定关系交易](#DeFi绑定关系交易)

# 创建DeFi分支

## 首先通过MakeOrigin创建DeFi子链的Origin Block

有两种DeFi奖励发放算法。makeorigin这个接口描述的详细说明[在这里](https://github.com/BigBang-Foundation/BigBang/wiki/JSON-RPC#makeorigin)。

### coinbasetype=0，固定衰减周期
makeorigin <子链Origin Block的父块的Block Hash> <该子链的owner地址> <该子链的初始发行数量amount> <该子链的分支名（唯一）> <该子链的符号名(symbol)> <该子链的挖矿奖励数额> 0 defi '{"mintheight": 挖矿高度（需要项目方填写）, "coinbasetype": 0(衰减类型，0表示固定衰减周期),"decaycycle": 1036800（挖矿奖励衰减周期，高度，这里是2年，60\*24\*30\*12\*2）, "coinbasedecaypercent": 50（挖矿奖励衰减到原来的百分比，这里是50%）, "initcoinbasepercent": 10（初始每个supplycycle周期的挖矿奖励百分比，这里是10%）, "rewardcycle": 1440（奖励周期，高度描述，这里是一天，60\*24）, "supplycycle": 43200（基数增长周期，高度描述，60\*24\*30）, "maxsupply": 1000000000（总发行上限，10个亿）, "stakerewardpercent": 50（持币奖励百分比，这里是50%）, "promotionrewardpercent": 50（推广奖励百分比，这里是50%）, "stakemintoken": 100（参与持币量排名的最小准入量）, "mappromotiontokentimes": [{"token":10000, "times":10}]}（推广收益的公式参数，当前表示小于等于10000币量的部分乘以10）'

以下是实际例子:

makeorigin 0000000006854ebdc236f48dbbe5c87312ea0abd7398888374b5ee9a5eb1d291 1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm 20000000 DEFI DEFI 0 0 defi '{"mintheight": 250, "coinbasetype": 0, "decaycycle": 1036800, "coinbasedecaypercent": 50, "initcoinbasepercent": 10, "rewardcycle": 1440, "supplycycle": 43200, "maxsupply": 1000000000, "stakerewardpercent": 50, "promotionrewardpercent": 50, "stakemintoken": 100, "mappromotiontokentimes": [{"token":10000, "times":10}]}'

### coinbasetype=1，指定衰减周期
makeorigin <子链Origin Block的父块的Block Hash> <该子链的owner地址> <该子链的初始发行数量amount> <该子链的分支名（唯一）> <该子链的符号名(symbol)> <该子链的挖矿奖励数额> 0 defi '{"mintheight": 挖矿高度（需要项目方填写）, "coinbasetype": 1(衰减类型，1表示指定衰减周期),"mapcoinbasepercent":[{"height":10000, "percent":10},{"height":20000, "percent":8}]（10000高度以下，每个supplycycle周期的挖矿奖励为10%，10000-20000是8%）, "rewardcycle": 1440（奖励周期，高度描述，这里是一天，60\*24）, "supplycycle": 43200（基数增长周期，高度描述，60\*24\*30）, "maxsupply": 1000000000（总发行上限，10个亿）, "stakerewardpercent": 50（持币奖励百分比，这里是50%）, "promotionrewardpercent": 50（推广奖励百分比，这里是50%）, "stakemintoken": 100（参与持币量排名的最小准入量）, "mappromotiontokentimes": [{"token":10000, "times":10}]}（推广收益的公式参数，当前表示小于等于10000币量的部分乘以10）'

以下是实际例子:

makeorigin 0000000006854ebdc236f48dbbe5c87312ea0abd7398888374b5ee9a5eb1d291 1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm 20000000 DEFI DEFI 0 0 defi '{"mintheight": 250, "coinbasetype": 1, "mapcoinbasepercent":[{"height":10000, "percent":10},{"height":20000, "percent":8}] "rewardcycle": 1440, "supplycycle": 43200, "maxsupply": 1000000000, "stakerewardpercent": 50, "promotionrewardpercent": 50, "stakemintoken": 100, "mappromotiontokentimes": [{"token":10000, "times":10}]}'

## 添加该子链的Fork模板

addnewtemplate fork '{"redeem":"[赎回地址，谁能把钱取回]","fork":"[makeorigin返回的fork id]"}'

以下是实际例子：

addnewtemplate fork '{"redeem":"1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm","fork":"[makeorigin返回的fork id]"}'

## 通过交易的方式把MakeOrigin返回的Origin Block的十六进制字数据发送到Fork模板上

sendfrom <有余额创建分支的地址> <addnewtemplate fork返回的模板地址> 100000 -d=<makeorigin返回的Hex字符串>

以下是实际例子

sendfrom 1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm  [addnewtemplate fork返回的模板地址] 100000 -d=[makeorigin返回的Hex字符串]

---

# 设置挖矿高度

## 版本号
v2.2.5以上版本

## 要求
当创建DeFi分支时，指定mintheight为0表示立即挖矿。未指定mintheight或者指定其为-1，表示暂不挖矿，可以在将来用一笔特殊交易触发挖矿

## 触发挖矿交易
 - 当mintheight未指定或其值为-1
 - 由fork的owner发起一笔交易。from是owner，to也是owner，fork是该DeFi的forkid，type=3，mintheight设置为开始挖矿高度
 - 这种类型的交易最多只能设置一次
 - mintheight的高度必须大于当前分支的高度。如果该交易上链时，mintheight <= 当前的分支高度，会从txpool中删除不能上链
 - RPC示例：sendfrom owner owner 0.01 -f=forkid -type=3 -mintheight=height

---

# DeFi绑定关系交易

DeFi中绑定上下级推广关系，需要type=2的交易，由上级发给下级。

## 旧的绑定交易
在DeFi分支上，某个地址没有上级的情况。由上级地址直接发给下级一笔type=2的交易即可，上下级支持`公钥地址`和`多签地址`

## 新的绑定交易
由于旧的绑定交易无法避免第三方扫链，抢先绑定下级。于是设计了新的绑定方式：
```
主要思路是使用上下级共享的一个密钥对来强绑定关系：
1、上级用户有一个密钥对，称parent_privkey，parent_pubkey（地址是parent_address）
2、下级用户有一个密钥对，称sub_privkey，sub_pubkey（地址是sub_address）
3、下级用户产生一个共享密钥对，用于上级用户绑定关系，称shared_privkey，shared_pubkey
4、下级用户用sub_privkey对blake2b(“DeFiRelation” + forkid + shared_pubkey字符串)签名得到sub_sign
5、下级将sub_sign、shared_privkey、sub_pubkey放到二维码中
6、上级获得了以上信息后，用shared_privkey对blake2b(“DeFiRelation” + parent_pubkey字符串)签名得到parent_sign
7、上级将shared_pubkey按内存序输出16进制reversed_shared_pubkey（和小端序的shared_pubkey相反）
8、上级将reversed_shared_pubkey，sub_sign，parent_sign，放到交易的vchData字段，发起“绑定关系交易”, from是parent_address，to是sub_address，交易发送到forkid的分支上。vchData的内容是二进制格式（shared_pubkey+sub_sign+parent_sign）
9、其他节点验证：
  (1)通过交易from获得parent_address
  (2)通过交易to获得sub_address，进而获得sub_pubkey
  (3)解析vchData，获得sub_sign、parent_sign、shared_pubkey
  (4)用shared_pubkey和(“DeFiRelation”+parent_pubkey)校验parent_sign，用sub_pubkey和(“DeFiRelation”+forkid+shared_pubkey)校验签名sub_sign

该方案的逻辑：
1、shared_privkey在绑定关系前只有上下级两者知道
2、sub_sign表示下级用户确认该签名的用途：“DeFiRelation”表示用于DeFi关系（不会被未来相似的签名功能利用进行重放攻击），forkid指定具体的分支、shared_pubkey对应于shared_privkey
3、parent_sign表示上级用户拥有shared_privkey，“DeFiRelation”表示用于DeFi关系（不会被未来相似的签名功能利用进行重放攻击）
4、交易的from和to限制为上下级，结合sub_sign、parent_sign，强绑定了上下级两个用户
5、相同用户在不同的DeFi分支上必须有不同的shared_privkey，以防parent_sign签名被利用在其他分支上进行重放攻击。同一个分支下shared密钥对可以重新生成，不用保存在任何地方

举例：
1、sub_key（字符串显示，makekeypair和getpubkeyaddress的返回值）
sub_privkey: 
1dc5a5956c2de69f597cf20da70523b024470ae789e1d2bfc157c9605f17a33a
sub_pubkey: 
70147f8485c30dd50fc995f2f0b6a192bed4882be226747a51c7ee9a04d6299e
sub_address: 
1krmxc14txv3n2ykm4vh2q26mqt9a3dqgyaawj3yn1q1rb13z2hrfxzsp

2、parent_key（字符串显示，makekeypair和getpubkeyaddress的返回值）
parent_privkey: 
e7c5dbf5ff2d8157993fa8e5128791d8fa3c55a70540f3ca2a5bc86542cb5393
parent_pubkey: 
3bdc5190cd3283c81d6b7a186610ce4ada5e81c4f7fcb153b379afc6154d0014
parent_address: 
12g04t5e6nxwv6mxhzkvw90ayv95cw43631x6p7e8gcscv42hvgxqm0z2

3、shared_key（字符串显示，makekeypair和getpubkeyaddress的返回值）
shared_privkey: 
15c02b5f9eb6e516159c230011a87e57757645b53d3534958f910c08feb5c203
shared_pubkey: 
06c4246621002576ec70545f04f2cb75378e3f1a16eca2c596fc1c64f52e122b

4、forkid: 00000000b0a9be545f022309e148894d1e1c853ccac3ef04cb6f5e5c70f41a70 

5、sub_sign
sub_sign_str（"DeFiRelation" + forkid + shared_pubkey字符串）: 
DeFiRelation00000000b0a9be545f022309e148894d1e1c853ccac3ef04cb6f5e5c70f41a7006c4246621002576ec70545f04f2cb75378e3f1a16eca2c596fc1c64f52e122b
sub_sign_hash_str（blake2b(sub_sign_str) 16进制）: 
73ccc2e17fa00043c3d05266764d182fa8ed3468f6df14e0a30a65177c75baa1
sub_sign（16进制）: 
eb3540abf61b9cf57caef4a7c24054a5b8dfcb382de053b5377fcd76f05409f120d61b501c17745a676bc78197f456bc303be3d64a89aad69c587ba6ac86cf0c


6、parent_sign
parent_sign_str（"DeFiRelation" + parent_pubkey字符串）: 
DeFiRelation3bdc5190cd3283c81d6b7a186610ce4ada5e81c4f7fcb153b379afc6154d0014
parent_sign_hash_str（blake2b(parent_sign_str) 16进制）: 
dc7547feed1d145c21915a739f1fcc75f7b9f88ebe4dba176628844d6916803e
parent_sign（16进制）: 
c18283ceee6edf121c8bf4fb6ced8871e5e6020cb92419f710b6d588ee8fd2430f0f5f9fde8ede8f23f42269033be259d2a8aab3a7558f9a44a2e57040ddd301

7、vchData
vchData (shared_pubkey 16进制): 
2b122ef5641cfc96c5a2ec161a3f8e3775cbf2045f5470ec762500216624c406
vchData (shared_pubkey+sub_sign 16进制): 
2b122ef5641cfc96c5a2ec161a3f8e3775cbf2045f5470ec762500216624c406eb3540abf61b9cf57caef4a7c24054a5b8dfcb382de053b5377fcd76f05409f120d61b501c17745a676bc78197f456bc303be3d64a89aad69c587ba6ac86cf0c
vchData (shared_pubkey + sub_sign + parent_sign 16进制): 
2b122ef5641cfc96c5a2ec161a3f8e3775cbf2045f5470ec762500216624c406eb3540abf61b9cf57caef4a7c24054a5b8dfcb382de053b5377fcd76f05409f120d61b501c17745a676bc78197f456bc303be3d64a89aad69c587ba6ac86cf0cc18283ceee6edf121c8bf4fb6ced8871e5e6020cb92419f710b6d588ee8fd2430f0f5f9fde8ede8f23f42269033be259d2a8aab3a7558f9a44a2e57040ddd301
2b122ef5641cfc96c5a2ec161a3f8e3775cbf2045f5470ec762500216624c406652634c4a9df8bfa4d79d10d7987397009dcb0e9336a682c7c6737b1cdd98f51aa71335ac71284f55321903f2c6f953ef41d9f1ac3342118d9e066e671611b07c18283ceee6edf121c8bf4fb6ced8871e5e6020cb92419f710b6d588ee8fd2430f0f5f9fde8ede8f23f42269033be259d2a8aab3a7558f9a44a2e57040ddd301

```

### 新的绑定关系RPC操作示例
 - 上级用户生成parent_privkey，parent_pubkey: `makekeypair`。根据parent_pubkey生成parent_address: `getpubkeyaddress`
 - 下级用户生成sub_privkey，sub_pubkey: `makekeypair`。根据sub_pubkey生成sub_address: `getpubkeyaddress`
 - 下级用户生成shared_privkey，shared_pubkey: `makekeypair`
 - 下级用户用sub_privkey对blake2b(“DeFiRelation” + forkid + shared_pubkey字符串)签名得到sub_sign: `signmessage DeFiRelationxxxxx1 -privkey=sub_privkey -nop`
 - 其他用户验证sub_sign: `verifymessage sub_pubkey DeFiRelationxxxxx1 sub_sign -nop`
 - 上级用户用shared_privkey对blake2b(“DeFiRelation” + parent_pubkey字符串)签名得到parent_sign: `signmessage DeFiRelationxxxxx2 -privkey=shared_privkey -nop`
 - 其他用户验证parent_sign: `verifymessage shared_pubkey DeFiRelationxxxxx2 parent_sign -nop`
 - 上级获得shared_pubkey的内存序列reversed_shared_pubkey：`reversehex shared_pubkey`
 - 上级将reversed_shared_pubkey，sub_sign，parent_sign，放到交易的vchData字段，发起“绑定关系交易”: `sendfrom parent_address sub_address 0.01 -f=forkid -type=2 -d=reversed_shared_pubkey+sub_sign+parent_sign`