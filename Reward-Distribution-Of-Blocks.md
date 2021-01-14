### Total token
 - In five years, the total amount of tokens for block issuance is 1 billion
   + 1 to 5 months: CPoW about 20% 
   + 6 to 60 months: CPoW + EDPoS about 80%
 - After 5 years, the annual incentive growth rate of CPoW + EDPoS  production block is about 1%

### Detailed description of block rewards within 5 years
 - CPoW total rewards is 201,528,000
 - EDPoS+CPoW total rewards is 803,088,000
 - The total reward for the first five years is 1,004,616,000
 - Reward attenuation rules for using CPoW production block:5 months in total, once a month, 110 blocks less each time  

   + [1st month, 2nd month):Total 4.96%, reward 1153/block
   + [2nd month, 3rd month):Total 4.49%, reward 1043/block = 1153/block - 110/block
   + [3rd month, 4th month):Total 4.01%, reward 933/block  = 1043/block - 110/block
   + [4th month, 5th month):Total 3.54%, reward 823/block  = 933/block - 110/block
   + [5th month, 6th month):Total 3.07%, reward 713/block  = 823/block - 110/block  

 - Reward attenuation rules for using EDPoS+CPoW production block:55 months in total,the initial value is 63 blocks, once 5 months, 53 blocks less each time
   + [6th  month, 11th month):Total 12.95%, reward 603/block = 713/block - 110/block
   + [11th month, 16th month):Total 11.82%, reward 550/block = 603/block - 53/block
   + [16th month, 21st month):Total 10.68%, reward 497/block = 550/block - 53/block
   + [21st month, 26th month):Total 9.55%,  reward 444/block = 497/block - 53/block
   + [26th month, 31st month):Total 8.41%,  reward 391/block = 444/block - 53/block
   + [31st month, 36th month):Total 7.27%,  reward 338/block = 391/block - 53/block
   + [36th month, 41st month):Total 6.13%,  reward 285/block = 338/block - 53/block
   + [41st month, 46th month):Total 4.99%,  reward 232/block = 285/block - 53/block
   + [46th month, 51st month):Total 3.85%,  reward 179/block = 232/block - 53/block
   + [51st month, 56th month):Total 2.71%,  reward 126/block = 179/block - 53/block
   + [56th month, 61st month):Total 1.57%,  reward 73/block  = 126/block - 53/block
   + [61st month, ∞):1% growth per year,reward 20/block = 73/block - 53/block
 - Assume 30 days per month

### Sketch Map
#### Schematic diagram of rewards obtained through CPoW production block:

```
（month）   1           2           3           4           5           6
        |___________|___________|___________|___________|___________|
（token）     4.96%      4.49%      4.01%        3.54%       3.07%
```

#### Schematic diagram of rewards obtained through CPoW + EDPoS production block:

```
（month）   6       11      16      21      26      31      36      41      46      51      56      61
        |_______|_______|_______|_______|_______|_______|_______|_______|_______|_______|_______|_______|
（token） 12.95%  11.82%  10.68%   9.55%   8.41%   7.27%   6.13%   4.99%   3.85%   2.71%   1.57%     1%
```

## Plan of New Coinbase by Community Vote
Total token:
 - In 20 years, the total amount of tokens for block issuance is 1 billion
   + 1 to 5 months: CPoW about 20% 
   + 6 to 16 months: the first section of CPoW+EDPoS about 24%
   + 17 to 240 months: the second section of CPoW+EDPoS about 56%
 - After 20 years, the growth rate of CPoW + EDPoS is about 0.5% per year

The description of block reward within 20 years
 - CPoW section reward: 201,528,000 token
 - The first section of EDPoS+CPoW reward: 249,048,000
 - The second section of EDPoS+CPoW reward: 583,200,000
 - The total in 20 years reward: 1,033,776,000
 - CPoW：for 5 months, reduction 110/block per one month
   + [1st month, 2nd month): 4.82% of total, coinbase 1153/block
   + [2nd month, 3rd month): 4.36% of total, coinbase 1043/block = 1153/block - 110/block
   + [3rd month, 4th month): 3.9% of total, coinbase 933/block = 1043/block - 110/block
   + [4th month, 5th month): 3.44% of total, coinbase 823/block = 933/block  - 110/block
   + [5th month, 6th month): 2.98% of total, coinbase 713/block = 823/block  - 110/block
 - The first section of EDPoS+CPoW: for 10 months, begin with 603/block, reduction 53/block per 5 months
   + [6th month, 11th month): 12.6% of total, coinbase 603/block = 713/block - 110/block
   + [11th month, 16th month): 11.49% of total, coinbase 550/block = 603/block - 53/block
 - The second section of EDPoS+CPoW: for 225 months, begin with 100/block(old coinbase / 5), reduction 10/block per 25 months
   + [16th month, 41st month): 10.45% of total, coinbase 100/block = (550/block - 53/block) / 5
   + [41st month, 66th month): 9.4% of total, coinbase 90/block = 100/block - 10/block
   + [66th month, 91st month)：8.36% of total, coinbase 80/block = 90/block - 10/block
   + [91st month, 116th month)：7.31% of total, coinbase 70/block = 80/block - 10/block
   + [116th month, 141st month)：6.27% of total, coinbase 60/block = 70/block - 10/block
   + [141st month, 166th month)：5.22% of total, coinbase 50/block = 60/block - 10/block
   + [166th month, 191st month)：4.18% of total, coinbase 40/block = 50/block - 10/block
   + [191st month, 216th month)：3.13% of total, coinbase 30/block = 40/block - 10/block
   + [216th month, 241st month)：2.09% of total, coinbase 20/block = 30/block - 10/block
   + [241st month, ∞)：increase 0.5% per year, coinbase 10/block = 20/block - 10/block
 - Assume 30 days per month