| Method           |   Ja->Zh   |  Zh->Ja   |   Ja->En   |   En->Ja  |
|------------------|:----------:|:---------:|:----------:|:---------:|
| Nothing          |   [30.99](#20161221)    |   [39.03](#20161026.2)   |    [21.70](#20161110)   |  [30.22](#20161118)    |
| [Jean+ 2015]     |  31.73   | 39.69 | 22.17  | 30.70 |
| BPE              |   [31.84](#20161224)         |   [39.74](#20161029)   |    [21.88](#20161112)   |  [30.87](#20161121)    |
| Replace          |  [31.66](#20161227)  |   [39.29](#20161209)   |    [22.19](#20161127)   |  [29.86](#20161124)    |
| Replace(Limit(5))          |  [32.24](#20170110)  |  [39.76](#20170110.2)         |   [22.20](#20170118)     | [30.72](#20170119.2)  |
| Limit(5)-UNK        |  [32.02](#20161228)  |          [40.32](#20170104) |   [22.35](#20170117.2)         |  [31.27](#20170119)         |

20161026.2
--------
- test
   \# tokens src: 61732   of which 966 (1.564829%) are unknown

20161029
--------
- test

   \# tokens src: 63626   of which 2 (0.003143%) are unknown

20161110
--------
- test

   \# tokens src: 47674   of which 651 (1.365524%) are unknown

20161112
--------
- test

   \# tokens src: 48897   of which 2 (0.004090%) are unknown

20161118
--------
- test

  \# tokens src: 45002   of which 1142 (2.537665%) are unknown 
20161121
--------
- test

   \# tokens src: 47129   of which 1 (0.002122%) are unknown

20161124
--------

20161127
--------

20161209
--------


20161221
--------
- test
 
 \# tokens src: 69234   of which 647 (0.934512%) are unknown

 \# tokens tgt: 62440   of which 1060 (1.697630%) are unknown

20161224
--------
BPE on ASPEC-JC

- test

 \# tokens src: 70840   of which 1 (0.001412%) are unknown

20161227
--------
Replace on ASPEC-JC.


20161228
--------
Experiment of Limit-UNK

20170101
--------
Experiment of Limit(5)-UNK for ASPEC-JE


20170104
--------
Experiment of Limit(5)-UNK for ASPEC-CJ


20170106
--------
Experiment of Limit(5)-UNK for ASPEC-EJ


20170107
--------
Experiment of Replace(Limit(5)) for ASPEC-JE

20170108
--------
Experiment of Replace(Limit(5)) for ASPEC-EJ

20170110
--------
Experiment of Replace(Limit(5)) for ASPEC-JC


20170110.2
--------
Experiment of Replace(Limit(5)) for ASPEC-CJ


20170113
--------

Experiment of Multi(5) for ASPEC-JC
vocabulary size is 10K-10K

20170113.2
----------
c2c on ASPEC-JC

20170113.3
----------
c2c on ASPEC-JE

20170117
----------
c2c on ASPEC-EJ


20170117.2
----------


20170118
--------

20170119
--------
Limit(5)-UNK on ASPEC-EJ

20170119.2
----------
Replace(Limit(5)) on ASPEC-EJ

20170119.3
----------

c2c on ASPEC-CJ

20170120
--------
Experiment of Nothing for ASPEC-JC
vocabulary size is 10K-10K

20170128
--------

Limit(5)-UNK + Number on ASPEC-JE


20170128.2
----------

Limit(5)-UNK on ASPEC-JE with 1K voc size


20170129
--------

- test

   \# tokens src: 47400   of which 11942 (25.194093%) are unknown

   \# tokens tgt: 44633   of which 12062 (27.024847%) are unknown