### 一、新节点接入bigbang网络的方法：<br>
* 方法一：通过DNSeed接入bigbang网络，缺省情况程序中内置了多个DNSeed服务器地址，程序启动后会根据内置DNSeed地址，连接DNSeed服务器，从DNSeed服务器获得其它节点的地址列表，然后程序再与这些节点连接，从而接入bigbang网络；如果内置的DNSeed服务器不能正常使用，还可以在配置文件中添加可用DNSeed服务器地址，程序从可用DNSeed服务器中获取节点地址列表，然后连接节点接入bigbang网络。<br>
添加DNSeed服务器地址配置参数的方法：在bigbang.conf配置文件中，添加dnseed参数，该参数包括DNSeed服务器的IP地址和端口号（IPV4的格式为：ip:port，IPV6的格式为：[ip]:port），如果没有配置端口，则使用缺省DNSeed服务器的端口，缺省端口为9906。<br>
<br>

* 方法二：需要有可信的节点地址列表，直接在配置文件中添加节点的地址，程序连接这些地址的节点，通过这些节点接入bigbang网络；程序会通过与节点握手过程中交换地址，再发现其它的节点，从而可以拓展可连接节点表。<br>
添加连接节点地址的方法：在bigbang.conf配置文件中，添加addnode参数，该参数包括节点的IP地址和端口号（IPV4的格式为：ip:port，IPV6的格式为：[ip]:port），如果没有配置端口，则使用缺省端口号，缺省端口号为9901；可以在配置文件中添加多行该参数，每行为一个节点的地址和端口。<br>


### 二、接入bigbang网络的节点配置<br>
在用户目录下，即home目录下的用户目录，新建目录：.bigbang，并在该目录下新建配置文件bigbang.conf，在该配置文件中添加如下配置：<br>
测试配置例子：<br>
testnet<br>
listen4<br>
statdata<br>
dnseed=15.188.165.143<br>
gateway=<br>
cryptonightaddress=<br>
cryptonightkey=<br>
mpvssaddress=<br>
mpvsskey=<br>
<br>
参数说明：<br>
* testnet：为测试网络参数，表示接入的是测试网络（必填）；<br>
* listen4：监控IPV4地址（必填）；<br>
* statdata：统计数据开关，缺省为false，如果有此参数，则可以查询统计数据（选填）；<br>
* dnseed：dnseed服务器地址，本次测试的dnseed服务器IP为18.138.93.175（必填）；<br>
* gateway：指本节点的对外服务的地址，如果其它节点要连接本节点，是连接该地址；如果不填写该参数，则不对外提供服务；如果节点服务器在公网上（服务器上的IP就是公网IP），则填写本机IP地址；如果节点不在公网上，而是在内网，则需要填写节点对应的公网IP地址，并且需要在路由器上映射9903端口到本节点主机上；如果服务器为云服务器，可能公网IP不在服务器上，即服务器上是内网IP，则公网IP需要向云服务器营运商获取，该参数需要填写云服务器营运商分配的公网IP，如果云服务器营运商没有全部开放端口，还需要开通（或映射）9903端口。（选填）。注：如果不填写该参数，则需要删除该参数或注释该参数。<br>
注：查询自已的公网IP的方法之一：在浏览器上打开ip138.com，找到“您的IP地址是"后面的为公网IP。<br>
* cryptonightaddress和cryptonightkey：为POW挖矿的相关参数，该参数可以不填写，则不参与POW挖矿，如果填写了该参数，则参与POW挖矿，配置方法参见“配置POW挖矿的参数”。（选填）<br>
* mpvssaddress和mpvsskey：为DPOS挖矿的相关参数，该参数可以不填写，则不参与DPOS挖矿，如果填写了该参数，则参与DPOS挖矿，配置方法同POW相同。（选填）<br>
<br>
注：如果不采用dnseed方式接入网络，即采用直接连接节点方式，则需要将dnseed参数删除或注释，并添加addnode参数，该参数包括节点的IP和端口，可以添加多行该参数，即添加多个节点。<br>
<br>
1）配置POW挖矿的参数：<br>
cryptonightaddress：该参数为奖励可花费的地址，花费奖励TOKEN需要使用该地址对应的私钥才可以花费；<br>
cryptonightkey：挖矿私钥，用于矿工打包签名的私钥；<br>
<br>
a）生成私钥、公钥、地址的方法：<br>
运行bigbang -debug；<br>
运行bigbang-cli；<br>
输入命令makekeypair，则会输出私钥和公钥，保存这两个；<br>
输入命令getpubkeyaddress，把前面生成的公钥，即pubkey，作为参数执行该命令，可得到对应的地址，如：getpubkeyaddress 2389e7bf07c3af2aa27cab4e52781225614bfb11056232257de6bf7130331583<br>
<br>
b）按照生成私钥、公钥、地址的方法，生成两组私钥及公钥和地址，将一组的地址填写到参数cryptonightaddress里，一组的私钥填写到参数cryptonightkey里；<br>
<br>
c）如果要在钱包中查询POW挖矿奖励的TOKEN，则需要在钱包中添加POW挖矿模板地址，添加命令及参数如下：<br>
命令格式：addnewtemplate mint '{"mint": "挖矿公钥", "spent": "钱包地址"}' <br>
参数说明：<br>
      挖矿公钥：是cryptonightkey参数的私钥对应的公钥；<br>
      钱包地址：与cryptonightaddress参数一至；<br>
<br>
d）如果要花费奖励TOKEN，则需要导入奖励的钱包地址，即参数cryptonightaddress的地址对应的私钥需要导入钱包，方法如下：<br>
命令格式：importprivkey 私钥 设置密码<br>
参数说明：<br>
       私钥：参数cryptonightaddress的地址对应的私钥；<br>
       设置密码：地址的加锁密码，在花费之前需要解锁地址，才可以花费，解锁地址时需要输入该密码；<br>
<br>
e）花费奖励TOKEN，需要先解锁钱包地址对应的公钥，即参数cryptonightaddress的地址对应的公钥，然后才可以使用sendfrom生成交易，而该命令的源地址为POW挖矿模板地址，方法如下：<br>
listkey：查询钱包中的公钥<br>
unlock：解锁公钥，如：unlock 2389e7bf07c3af2aa27cab4e52781225614bfb11056232257de6bf7130331583 123<br>
sendfrom：生成交易，源地址为POW挖矿模板地址，目的地址可以任意；<br>
<br>
<br>
2）配置参数后，运行bigbang程序：<br>
方法一：前端运行，命令：bigbang<br>
方法二：后台运行，命令：bigbang -daemon<br>
<br>


### 三、测试方法：<br>
1）下载程序并安装，配置好相关参数后，启动bigbang程序；<br>
可执行程序下载地址（请选择最新版下载）：  
https://github.com/BigBang-Foundation/BigBang/releases  
* linux：解压后，直接运行程序即可启动，如果在后面带-debug参数，则会显示更多日志信息，如果带-daemon参数，则为后台运行。<br>
* windows：解压后，可直接运行程序，程序会在程序所在目录的上级目录，创建home目录以及home目录下的用户目录，在用户目录下保存数据文件，及配置文件和日志文件；程序后面带的参数与linux的方法相同。<br>
* mac：解压后，可直接运行程序，数据及配置文件保存目录为：~/Library/Application/Support/BigBang。<br>
<br>
客户端程序获得方法：<br>
将bigbang程序拷贝一份，文件名为bigbang-cli，操作方法：<br>
cp bigbang bigbang-cli<br>
<br>
<br>
2）再启动bigbang-cli程序，该程序为RPC客户端程序，用于操作RPC命令；<br>
启动方法：bigbang-cli -rpcport=9904<br>
<br>
3）首先使用listpeer命令查询与其它节点的连接情况，如果有节点已连接，则会显示节点连接信息；<br>
例：listpeer<br>
<br>
4）使用以下命令查询当前链的情况：<br>
a）listfork：查询所有分支列表，至少有一条信息，即为主链信息，如果有多条分支链，则会显示分支链的相关信息；<br>
例：listfork<br>
<br>
b）getforkheight：查询链的当前块高度，不带参数时，查询主链的块高度，如果带-f参数，则查询指定分支链的块高度；<br>
例：<br>
getforkheight<br>
getforkheight -f=22b00c5fe28282af339ec6eb85f5b8667ff462b366b37e784f1eed7dbf1cc6ef<br>
<br>
c）getblockhash：查询指定高度的块HASH，参数为高度值，如果带-f参数，则查询指定分支链的块HASH；<br>
例：<br>
getblockhash 2<br>
getblockhash 2 -f=22b00c5fe28282af339ec6eb85f5b8667ff462b366b37e784f1eed7dbf1cc6ef<br>
<br>
d）getblock：查询指定块HASH的块信息，包括块的共识类型，奖励交易HASH，块中包含的交易HASH表等；<br>
例：getblock 845326d3787c0fa3d55303caaacd3e79a045cb2ce6e24fe02718b81dc9869fff<br>
<br>
e）gettransaction：查询指定交易HASH的交易信息，参数为交易HASH；<br>
例：gettransaction 5d53affee90a2dcffcd3a1ed263f272044585449dd28c81fd4f59cbfe97f4b06<br>
<br>
f）gettxpool：查询当前交易池中的待打块的交易数量，如果带-f参数，则查询指定分支链的交易池；<br>
例：<br>
gettxpool<br>
gettxpool -f=22b00c5fe28282af339ec6eb85f5b8667ff462b366b37e784f1eed7dbf1cc6ef<br>
<br>
h）querystat：查询本机出块统计和P2P同步统计，可以查询P2P同步统计信息，了解与其它节点的同步情况；以分钟为统计间隔，可查询最近一天的统计数据。<br>
例：<br>
查询本机出块统计：querystat maker<br>
查询P2P同步统计：querystat p2psyn<br>
<br>

5）钱包测试方法：<br>
添加私钥及地址到钱包的方法：<br>
方法一：getnewkey：生成一组新的私钥、公钥、地址；<br>
例：getnewkey 123<br>
<br>
方法二：importprivkey：导入私钥，并同时生成公钥、地址；<br>
例：importprivkey fba4da790a0cb8accfe5f668b75d5a7b14b696e6f4a153cc4877307d3a575f49 123<br>
<br>
方法三：importwallet：将之前导出的钱包，通过该命令可导入到当前钱包中；<br>
例：importwallet /home/wallet.dat<br>
<br>
钱包查询操作：<br>
a）getbalance：查询钱包中的各个地址的余额，如果地址没有交易，则不会显示余额信息，如果带-f参数，则查询指定分支链的余额；<br>
例：<br>
getbalance<br>
getbalance -f=22b00c5fe28282af339ec6eb85f5b8667ff462b366b37e784f1eed7dbf1cc6ef<br>
b）listkey：查询钱包中的公钥列表；<br>
例：listkey<br>
c）listaddress：查询钱包中的地址列表；<br>
例：listaddress<br>
<br>
钱包交易操作：<br>
a）unlock：私钥解锁，如果需要生成交易，则需要将本地的私钥解锁，才可以生成交易，该命令需要输入私钥的密码，即生成或导入私钥时，设置的密码；<br>
例：unlock 7444f3efd0ae766fd7c7d21f375c7039d04fb85520439148217834055bb9c7b4 123<br>
<br>
b）sendfrom：生成交易，至少需要输入三个参数：交易的源地址、目的地址、交易TOKEN数，也可指定交易费用，交易上链的分支HASH等；<br>
例：
sendfrom 1pk3vjpr56hw22j4h8cg5be2ft0wq0q1q3z9cfnvfetqd1vzk8ht11pav 184t9n3j4tv5k0p5gmg8k3s1t3x5tm8v50m8qts9qn89qxn3yrt2cpn2j 100<br>
<br>
c）getbalance：查询交易后的余额，刚交易后，会显示未确认的TOKEN数，源地址则显示找零的TOKEN数，目的地址则显示接收的TOKEN数；<br>
<br>
注：命令的详细使用说明，可以使用：help 命令名，查看命令使用说明；<br>
<br>

### 四、创建分支方法：<br>
**1）makeorigin：创建分支数据，包括分支的相关参数。<br>**
命令格式：<br>
makeorigin <"prev"> <"owner"> <$amount$> <"name"> <"symbol"> <$reward$> <"halvecycle"> (-i|-noi*isolated*) (-p|-nop*private*) (-e|-noe*enclosed*)<br>
<br>
参数说明：<br>
prev：新分支前一块HASH，从该块之后分叉。（必填）<br>
owner：新分支所有者的地址，或者新分支抵押地址，需要从该地址转抵押TOKEN到分支模板地址。（必填）<br>
amount：新分支初始TOKEN数。（必填）<br>
name：新分支名称。（必填）<br>
symbol：新分支符号。（必填）<br>
reward：为新分支出块的矿工奖励的TOKEN数，出分支主块才有奖励，而子块没有奖励。（必填）<br>
halvecycle：奖励折半方案，如果值为0，则按固定方式奖励，即出每个主块的奖励TOKEN数一样；如果值大于0，则为奖励折半块数（高度），高度每增加该数后，奖励TOKEN数将减半，而初始奖励TOKEN为reward这个参数值。（必填）<br>
-i|-noi*isolated*：是否为独立分支，缺省为true。（选填）<br>
-p|-nop*private*： 是否为私有分支，缺省为false。（选填）<br>
-e|-noe*enclosed* ： 是否继承父分支，缺省为false。（选填）<br>
<br>
命令输出：<br>
hash：分支HASH。<br>
hex：分支起源BLOCK数据。<br>
<br>
例：<br>
命令：<br>
makeorigin e96f1d8ec9bdc8e3b56a992f183d5c384603edabe655e4e839fdee9ec57b2abf 1hr00vyf9kgk6m1xberqfq6jpxq1rhfbkmftg22ywph9sp41t5qznwstq 50000 testfork001 testfork001 30 0<br>
<br>
输出分支HASH：<br>
{<br>
    "hash" : "432cd4026a26f84f357767f1b22b0989c4cd2749f6269e021a7f29ed53e58925",<br>
    "hex" : "010000ffc06f585abf2a7bc59eeefd39e8e455e6abed0346385c3d182f996ab5e3c8bdc98e1d6fe900000000000000000000000000000000000000000000000000000000000000008a8001000000e10b74657374666f726b303031e20b74657374666f726b3030314301a400743ba40b000000a580c3c90100000000a664000000000000008700000000e821018e000df9e99c266a07ab762efb9a56edc388bd73a3f5010bdcb4539b103a2dffc9bf2a7bc59eeefd39e8e455e6abed0346385c3d182f996ab5e3c8bdc98e1d6fe98a0000000001000001c06f585a00000000000000000000000000000000000000000000000000000000000000000000000000018e000df9e99c266a07ab762efb9a56edc388bd73a3f5010bdcb4539b103a2dff00743ba40b00000000000000000000000b74657374666f726b303031000040a5738486cf019842b2a1a03202e1559efd3d5cd4544d9f024712f2bceb47b8640b7ac7f81cedf25cdb7fecd65cc68662483881b1c40c0365bb975c3116e0d803"<br>
}<br>
<br>
**2）addnewtemplate：添加分支模板地址。<br>**
命令格式：<br>
addnewtemplate fork '{"redeem": "owner-address", "fork": "makeorigin-result"}'<br>
<br>
参数说明：<br>
owner-address：为新分支所有者的地址，与makeorigin命令中的owner参数一至。<br>
makeorigin-result：指makeorigin输出hash参数值，为新分支HASH值。<br>
<br>
命令输出模板地址。<br>
<br>
例：<br>
命令：<br>
addnewtemplate fork '{"redeem": "1hr00vyf9kgk6m1xberqfq6jpxq1rhfbkmftg22ywph9sp41t5qznwstq", "fork": "432cd4026a26f84f357767f1b22b0989c4cd2749f6269e021a7f29ed53e58925"}'<br>
<br>
输出分支模板地址：<br>
20c03ga3kkkp7tg5vm0t8vngn1h51vsw7e0qpfh3j103j8z89eayvw5j6<br>
<br>
**3）sendfrom：从分支所有者的地址向分支模板地址转入TOKEN，分支所有者的地址为makeorigin命令中的owner参数值。<br>**
命令格式：<br>
sendfrom owner-address fork-template-address amount -f=parent-fork-hash -d=fork-data<br>
<br>
参数说明：<br>
owner-address：分支所有者的地址，与makeorigin命令中的owner参数一至。<br>
fork-template-address：分支模板地址，由addnewtemplate命令输出的地址。<br>
amount：转入TOKEN数，即抵押TOKEN数。<br>
-f=parent-fork-hash：父分支HASH。<br>
-d=fork-data：由makeorigin命令输出的数据，即输出参数hex的值。<br>
<br>
例：<br>
命令：<br>
sendfrom 1hr00vyf9kgk6m1xberqfq6jpxq1rhfbkmftg22ywph9sp41t5qznwstq 20c03ga3kkkp7tg5vm0t8vngn1h51vsw7e0qpfh3j103j8z89eayvw5j6 20000 -f=e96f1d8ec9bdc8e3b56a992f183d5c384603edabe655e4e839fdee9ec57b2abf -d=010000ffc06f585abf2a7bc59eeefd39e8e455e6abed0346385c3d182f996ab5e3c8bdc98e1d6fe900000000000000000000000000000000000000000000000000000000000000008a8001000000e10b74657374666f726b303031e20b74657374666f726b3030314301a400743ba40b000000a580c3c90100000000a664000000000000008700000000e821018e000df9e99c266a07ab762efb9a56edc388bd73a3f5010bdcb4539b103a2dffc9bf2a7bc59eeefd39e8e455e6abed0346385c3d182f996ab5e3c8bdc98e1d6fe98a0000000001000001c06f585a00000000000000000000000000000000000000000000000000000000000000000000000000018e000df9e99c266a07ab762efb9a56edc388bd73a3f5010bdcb4539b103a2dff00743ba40b00000000000000000000000b74657374666f726b303031000040a5738486cf019842b2a1a03202e1559efd3d5cd4544d9f024712f2bceb47b8640b7ac7f81cedf25cdb7fecd65cc68662483881b1c40c0365bb975c3116e0d803<br>
<br>
输出交易HASH：<br>
5d6e1051cf9518edebad13dd96b1a2b5b0acef664bc7ac7252cc4c9da0da74fd<br>
<br>

### 五、测试问题上报方法：<br>
1）将测试过程中发现的问题，提交到github的issues中；<br>
2）每条issues需要简洁明了的描述问题的主题，并详细描述问题的相关内容，包括：测试环境，测试方法，问题现象等；<br>
3）提问题者可以选择自已处理问题，也可以只提问题，由其它人员处理问题；<br>
4）如果提交的代码是为解决某个issues中的问题，则在提交代码的commit中，需要添加issues的编号，编号前加#，如：#33，这样在issues可以查看到对应的commit，也可以在commit中查看到对应的issues问题；<br>
<br>
