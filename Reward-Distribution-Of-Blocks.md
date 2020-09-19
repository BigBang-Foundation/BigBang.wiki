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
