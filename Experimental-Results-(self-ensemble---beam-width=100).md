===== 
ASPEC
===== 

| Method           |   Ja->Zh   |  Zh->Ja   |   Ja->En   |   En->Ja  |
|------------------|:----------:|:---------:|:----------:|:---------:|
| Nothing          |   [34.44](#20161221)    |   [42.62](#20161026.2)   |    [23.06](#20161110)   |  [32.64](#20161118)    |
| [Jean+ 2015]     |   35.34  | 43.48 | 23.75 | 33.19 |
| BPE              |   [34.74](#20161224)         |   [43.95](#20161029)   |    [23.98](#20161112)   |  [34.16](#20161121)    |
| Replace          |  [34.65](#20161227)  |   [43.07](#20161209)   |    [23.84](#20161127)   |  [32.96](#20161124)    |
| Replace(Limit(5))          |  [35.09](#20170110)  |  [43.16](#20170110.2)         |   [23.86*](#20170107), [23.27**](#20170118)     | [32.96*](#20170108),[33.00**](#20170119.2)  |
| Limit(5)-UNK        |  [35.07](#20161228)  |          [43.34](#20170104) |   [23.71*](#20170101), [24.17**](#20170117.2)         |  [33.16*](#20170106), [34.05**](#20170119)        |

※ For Replace, only Ja⇔Zh limited word2vec search space to 10,000 most frequent words in the vocabulary. 

※ The dictionaries used for Replace are the ones obtained from aligning both training and dev data for NMT. For Limit(5)-UNK, Chu-san's large dictionaries were used.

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