# 创建DeFi分支的步骤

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
