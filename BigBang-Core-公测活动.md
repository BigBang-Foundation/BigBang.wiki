- **公测周期：** 30天（CPoW 7天，EDPoS 23天）
- **开始时间：** 2019年9月25日
- **面向对象：** **注册时间在2019年以前的GitHub用户** & 非技术用户（[可参与活动三](https://github.com/BigBang-Foundation/BigBang/wiki/BigBang-Core-%E5%85%AC%E6%B5%8B%E6%B4%BB%E5%8A%A8#%E6%B4%BB%E5%8A%A8%E4%B8%89%E8%8A%82%E7%82%B9%E7%AB%9E%E9%80%89)）
- **报名方式：**

    1. 将BigBang Core 标记 Star，项目地址：[https://github.com/BigBang-Foundation/BigBang](https://github.com/BigBang-Foundation/BigBang)

    2. 按照模板创建[public gist](https://gist.github.com/)（模板：[https://gist.github.com/ponyhou/dd0f7d14029f9258f70aff3eafa779e5#file-bigbang-publictest-v-md](https://gist.github.com/ponyhou/dd0f7d14029f9258f70aff3eafa779e5#file-bigbang-publictest-v-md)），文件名为: **BigBang PublicTest V.md**

    3. 创建一个地址作为奖励接收地址，**正式上线后，所有的奖励将发送的到这个地址，没有地址则收不到奖励**

# 活动一：测试通关奖励

- **面向用户：注册时间在2019年以前的GitHub用户**

- 内容：按照以下要求进行测试通关并更新gist，全部完成后，即可获得**50 BBC**奖励

## **测试关卡：**   

###  **1) CPoW：**  
参考资料：[https://github.com/BigBang-Foundation/BigBang/wiki/POW%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97](https://github.com/BigBang-Foundation/BigBang/wiki/POW%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)   
 
  1. 开始CPoW，挖出矿后，将所得从模板地址转出到自己地址，并将交易信息（vchdata，需要转成16进制发送）设置 为自己的github用户名  
  2. 提交刚才的交易的txid到gist

###  **2) EDPoS：**  
参考资料：[https://github.com/BigBang-Foundation/BigBang/wiki/DPOS%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97](https://github.com/BigBang-Foundation/BigBang/wiki/DPOS%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)   
  #### **DPoS参与方式一：**  
  参与投票  将含有github用户名作为vchdata（需要转成16进制发送）的投票交易txid，提交到gist  
  #### **EDPoS参与方式二：**  
  创建节点给自己投票  将含有github用户名作为vchdata（需要转成16进制发送）的投票交易txid，提交到gist  将exporttemple输出数据提交到gist  


### **3) 创建分支**  **Fork Create**   
参考资料：[https://github.com/BigBang-Foundation/BigBang/wiki/fork%E5%88%9B%E5%BB%BA%E6%8C%87%E5%8D%97](https://github.com/BigBang-Foundation/BigBang/wiki/fork%E5%88%9B%E5%BB%BA%E6%8C%87%E5%8D%97)   
  1. 创建一个分支，自定义支链币种数量
  2. 将含有github用户名作为vchdata（需要转成16进制发送）的抵押交易的txid，提交到gist
  3. 将分支id提交到gist
 
### **4) 跨分支交易**  **Fork Transaction**   
参考资料：[https://github.com/BigBang-Foundation/BigBang/wiki/%E8%B7%A8%E9%93%BE%E4%BA%A4%E6%98%93](https://github.com/BigBang-Foundation/BigBang/wiki/%E8%B7%A8%E9%93%BE%E4%BA%A4%E6%98%93)

  1. 用已创建的分支与官方创建的分支进行跨链交易，交易内需要含有自己的github用户名作为vchdata（需要转成16进制发送）  

``
官方分支信息   
{
        "fork":"3e17a65f2d1c817bb11ecf32d0dde01195964ed573756770d801ad3f2b423879",
        "name":"first-fork",
        "symbol":"first-fork",
        "amount": 200000.000000,
        "reward": 20000.000000,
        "halvecycle": 10080,
        "isolated": true,
        "private": false,
        "enclosed": false,
        "owner":"1j6x8vdkkbnxe8qwjggfan9c8m8zhmez7gm3pznsqxgch3eyrwxby8eda"
}  
``  

  2. 提交txid到gist
 
### **5) 从多签地址转出**  **Multi-sign**

  1. 从多签地址转出一笔交易到官方指定地址(1ee994b2m1pfhemdngxryt9pc3r50wf0xf07ap0khe7fjh91zm29vg62a)，交易内需要含有自己的github用户名作为vchdata（需要转成16进制发送）  

  2. 提交txid到gist

### **6) 雪花交易压力**  **Pressure Transaction**

  1. 创建新地址作为发送地址，给新地址打币。
  2. 使用新地址无间断连续发送3000笔金额为0.001的交易，到官方指定地址(1djq2fk8qs4ksarywzcfdxwrqw0hav93a0xdh7d5k1a2f4962xvy3n34g)；交易内需要含有自己的github用户名作为vchdata(需要转成16进制发送)  
  3. 将发送地址与其十笔txid发送提交到gist 

# 活动二：重大Bug提交采纳奖励

- **面向用户：注册时间在2019年以前的GitHub用户**
- 内容：测试的过程中，通过issue上报提交BUG，被采纳后，即可获得**300 BBC**奖励
- **采纳规则：优先采纳涉及到安全层面，影响系统正常运转的问题。相同BUG按照提交时间先后顺序进行采纳**

# 活动三：节点竞选

- **面向全部用户，报名规则与技术用户相同**

- **在7天CPoW 中挖矿所得前十的用户**，将瓜分 **5000 BBC** 奖励

- **在23天EDPoS 中成功竞选到节点的用户**，每节点将获得 **1000 BBC** 奖励

# 奖励发放时间

参与用户所得奖励，将在公链上线三个月之后，校验gist发放
 

# Wiki文档

BigBang Core wiki  [https://github.com/BigBang-Foundation/BigBang/wiki](https://github.com/BigBang-Foundation/BigBang/wiki)  
JSON RPC [https://github.com/BigBang-Foundation/BigBang/wiki/JSON-RPC]
