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

※ Replace only takes f2e dictionary into account whereas Limit(5)-UNK takes both directions into account. This needs to be consistent.

20161026.2
--------

20161029
--------

20161110
--------

20161112
--------

20161118
--------

20161121
--------

20161124
--------
972/1141(0.851884) words were back-substituted

254 words are copied because of no dictionary entry


20161127
--------

547/651(0.840246) words were back-substituted

109 words are copied because of no dictionary entry

20161209
--------

653/727(0.898212) words were back-substituted 

102 words are copied because of no dictionary entry

20161221
--------
- training
 
 \# tokens src: 22014405   of which 159682 (0.725352%) are unknown
 
 \# tokens tgt: 19298591   of which 288435 (1.494591%) are unknown

- dev
 
 \# tokens src: 69250   of which 650 (0.938628%) are unknown
  
 \# tokens tgt: 61732   of which 966 (1.564829%) are unknown

- test
 
 \# tokens src: 69234   of which 647 (0.934512%) are unknown

 \# tokens tgt: 62440   of which 1060 (1.697630%) are unknown

20161224
--------


20161227
--------
Replace on ASPEC-JC.

516/585(0.882051) words were back-substituted

99 words are copied because of no dictionary entry

20161228
--------
Experiment of Limit-UNK

- training

  \# tokens src: 21982072   of which 126772 (0.576706%) are unknown

  \#tokens tgt: 19274859   of which 232644 (1.206982%) are unknown

- dev

  \# tokens src: 69124   of which 488 (0.705978%) are unknown

  \# tokens tgt: 62322   of which 864 (1.386348%) are unknown

- test
  \# tokens src: 69240   of which 425 (0.613807%) are unknown

Used `/loquat/otsuki/model/NMT/ASPEC-JC/treebank/baseline+5000/w2v.large.m5.w5.s100.zh`.

214/225(0.951111) words were back-substituted

30 words are copied because of no dictionary entry

20170101
--------
Experiment of Limit(5)-UNK for ASPEC-JE

- training

  \# tokens src: 28602218   of which 195511 (0.683552%) are unknown

  \#tokens tgt: 26570723   of which 508796 (1.914875%) are unknown

- dev

  \# tokens src: 47164   of which 446 (0.945637%) are unknown

  \# tokens tgt: 44549   of which 669 (1.501717%) are unknown

188/215(0.874419) words were back-substituted

15 words are copied because of no dictionary entry

20170104
--------
Experiment of Limit(5)-UNK for ASPEC-CJ

- training

  \# tokens src: 19281936   of which 222478 (1.153816%) are unknown

  \#tokens tgt: 21973647   of which 125520 (0.571230%) are unknown

- dev

  \# tokens src: 62361   of which 838 (1.343789%) are unknown

  \# tokens tgt: 69110   of which 492 (0.711909%) are unknown

221/235(0.940426) words were back-substituted

48 words are copied because of no dictionary entry

20170106
--------
Experiment of Limit(5)-UNK for ASPEC-EJ

- training

  \# tokens src: 26583837   of which 466828 (1.756060%) are unknown

  \#tokens tgt: 28548689   of which 195388 (0.684403%) are unknown

- dev

  \# tokens src: 44583   of which 619 (1.388422%) are unknown

  \# tokens tgt: 47093   of which 461 (0.978914%) are unknown

402/444(0.905405) words were back-substituted

36 words are copied because of no dictionary entry

20170107
--------
Experiment of Replace(Limit(5)) for ASPEC-JE

- training

  \# tokens src: 28792670   of which 224207 (0.778695%) are unknown

  \#tokens tgt: 26609718   of which 657775 (2.471935%) are unknown

- dev

  \# tokens src: 47400   of which 523 (1.103376%) are unknown

  \# tokens tgt: 44633   of which 888 (1.989559%) are unknown

455/560(0.812500) words were back-substituted

45 words are copied because of no dictionary entry

20170108
--------
Experiment of Replace(Limit(5)) for ASPEC-EJ

- training

  \# tokens src: 26609718   of which 640974 (2.408797%) are unknown

  \#tokens tgt: 28792666   of which 225863 (0.784446%) are unknown

- dev

  \# tokens src: 44633   of which 874 (1.958192%) are unknown

  \# tokens tgt: 47400   of which 531 (1.120253%) are unknown

402/444(0.905405) words were back-substituted

36 words are copied because of no dictionary entry

20170110
--------
Experiment of Replace(Limit(5)) for ASPEC-JC

- training

  \# tokens src: 22014405   of which 143247 (0.650697%) are unknown

  \#tokens tgt: 19298591   of which 267266 (1.384899%) are unknown

- dev

  \# tokens src: 69234   of which 586 (0.846405%) are unknown

  \# tokens tgt: 62440   of which 993 (1.590327%) are unknown

447/507(0.881657) words were back-substituted

66 words are copied because of no dictionary entry

20170110.2
--------
Experiment of Replace(Limit(5)) for ASPEC-CJ

- training

  \# tokens src: 19298591   of which 259359 (1.343927%) are unknown

  \#tokens tgt: 22014405   of which 139936 (0.635657%) are unknown

- dev

  \# tokens src: 62440   of which 962 (1.540679%) are unknown

  \# tokens tgt: 69234   of which 574 (0.829072%) are unknown

233/252(0.924603) words were back-substituted

48 words are copied because of no dictionary entry

20170113
--------

Experiment of Multi(5) for ASPEC-JC
vocabulary size is 10K-10K

- training

  \# tokens src: 21847675   of which 520195 (2.381009%) are unknown

  \#tokens tgt: 19166225   of which 593094 (3.094475%) are unknown

- dev

  \# tokens src: 68696   of which 1642 (2.390241%) are unknown

  \# tokens tgt: 61962   of which 1946 (3.140635%) are unknown

- test

  \# tokens src: 69011   of which 1614 (2.338758%) are unknown

1312/1392(0.942529) words were back-substituted

59 words are copied because of no dictionary entry

# 20170117.2

219/248(0.883065) words were back-substituted

17 words are copied because of no dictionary entry

# 20170118

499/597(0.835846) words were back-substituted

72 words are copied because of no dictionary entry

# 20170119

409/434(0.942396) words were back-substituted

39 words are copied because of no dictionary entry

# 20170119.2

867/1006(0.861829) words were back-substituted

147 words are copied because of no dictionary entry 