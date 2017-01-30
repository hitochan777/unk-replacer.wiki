===== 
ASPEC
===== 

| Method           |   Ja->Zh   |  Zh->Ja   |   Ja->En   |   En->Ja  |
|------------------|:----------:|:---------:|:----------:|:---------:|
| Nothing          |   [30.83](#20161221)    |   [38.82](#20161026.2)   |    [21.10](#20161110)   |  [29.84](#20161118)    |
| [Jean+ 2015]     |  31.56   | 39.48  | 21.68  | 30.33 |
| Char2Char        |  [29.54](#20170113.2)          | [33.79](#20170119.3)  | [20.63](#20170113.3)           | [28.02](#20170117)           | 
| BPE              |   [31.52](#20161224)         |   [39.55](#20161029)   |    [21.50](#20161112)   |  [30.41](#20161121)    |
| Replace          |  [31.30](#20161227)  |   [39.16](#20161209)   |    [21.79](#20161127)   |  [29.49](#20161124)    |
| Replace(Limit(5))          |  [32.03](#20170110)  |  [39.80](#20170110.2)         |   [21.51*](#20170107), [21.75**](#20170118)     | [30.05*](#20170108),[30.29**](#20170119.2)  |
| Limit(5)-UNK        |  [31.65](#20161228)  |          [40.24](#20170104) |   [21.54*](#20170101), [21.85**](#20170117.2)         |  [30.38*](#20170106), [30.91**](#20170119)         |
| Limit(5)-UNK + Number          |            |           |  [TBA](#20170128)  |           |
| [Jean+ 2015] \(10K-10K)          |  [31.55](#20170120)  |   ---    |    ---   |    ---    |
| Limit(5)-UNK \(10K-10K)          |  [31.39](#20170113)  |   ---    |    ---   |    ---    |
| [Jean+ 2015] \(1K-1K)          |  ---- |   ---    |    [TBA](unknown)    |    ---    |
| Limit(5)-UNK (1K-1K)          |  ----  |   ---    |    [TBA](#20170128.2)   |    ---    |

※ For Replace, only Ja⇔Zh limited word2vec search space to 10,000 most frequent words in the vocabulary. 

※ The dictionaries used for Replace are the ones obtained from aligning both training and dev data for NMT. For Limit(5)-UNK, Chu-san's large dictionaries were used.

* Small word2vec model for Japanese was used 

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
- test

   \# tokens src: 45002   of which 1 (0.002222%) are unknown

977/1141(0.856266) words were back-substituted

246 words are copied because of no dictionary entry

20161127
--------

- test

   \# tokens src: 47674   of which 0 (0.000000%) are unknown

534/651(0.820276) words were back-substituted

107 words are copied because of no dictionary entry

20161209
--------

- test

   \# tokens src: 61732   of which 239 (0.387157%) are unknown

634/727(0.872077) words were back-substituted

96 words are copied because of no dictionary entry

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
BPE on ASPEC-JC

- test

 \# tokens src: 70840   of which 1 (0.001412%) are unknown

20161227
--------
Replace on ASPEC-JC.

- test

   \# tokens src: 69250   of which 65 (0.093863%) are unknown

514/585(0.878632) words were back-substituted

96 words are copied because of no dictionary entry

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

  \# tokens src: 69240   of which 425 (0.613807%) are unknown (mem_min_freq=1) 

  \# tokens src: 69250   of which 377 (0.544404%) are unknown (mem_min_freq=3)

209/225(0.928889) words were back-substituted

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

- test

  \# tokens src: 47666   of which 438 (0.918894%) are unknown

- Before

190/215(0.883721) words were back-substituted

13 words are copied because of no dictionary entry

20170104
--------
Experiment of Limit(5)-UNK for ASPEC-CJ

- training

  \# tokens src: 19281936   of which 222478 (1.153816%) are unknown

  \#tokens tgt: 21973647   of which 125520 (0.571230%) are unknown

- dev

  \# tokens src: 62361   of which 838 (1.343789%) are unknown

  \# tokens tgt: 69110   of which 492 (0.711909%) are unknown

- test

  \# tokens src: 61717   of which 731 (1.184439%) are unknown

200/235(0.851064) words were back-substituted

11 words are copied because of no dictionary entry

20170106
--------
Experiment of Limit(5)-UNK for ASPEC-EJ

- training

  \# tokens src: 26583837   of which 466828 (1.756060%) are unknown

  \#tokens tgt: 28548689   of which 195388 (0.684403%) are unknown

- dev

  \# tokens src: 44583   of which 619 (1.388422%) are unknown

  \# tokens tgt: 47093   of which 461 (0.978914%) are unknown

- test

  \# tokens src: 44994   of which 679 (1.509090%) are unknown

400/444(0.900901) words were back-substituted

39 words are copied because of no dictionary entry

20170107
--------
Experiment of Replace(Limit(5)) for ASPEC-JE

- training

  \# tokens src: 28792670   of which 224207 (0.778695%) are unknown

  \#tokens tgt: 26609718   of which 657775 (2.471935%) are unknown

- dev

  \# tokens src: 47400   of which 523 (1.103376%) are unknown

  \# tokens tgt: 44633   of which 888 (1.989559%) are unknown

- test

  \# tokens src: 47674   of which 93 (0.195075%) are unknown

445/560(0.794643) words were back-substituted

46 words are copied because of no dictionary entry

20170108
--------
Experiment of Replace(Limit(5)) for ASPEC-EJ

- training

  \# tokens src: 26609718   of which 640974 (2.408797%) are unknown

  \#tokens tgt: 28792666   of which 225863 (0.784446%) are unknown

- dev

  \# tokens src: 44633   of which 874 (1.958192%) are unknown

  \# tokens tgt: 47400   of which 531 (1.120253%) are unknown

- test

  \# tokens src: 45002   of which 132 (0.293320%) are unknown

878/1006(0.872763) words were back-substituted

148 words are copied because of no dictionary entry

20170110
--------
Experiment of Replace(Limit(5)) for ASPEC-JC

- training

  \# tokens src: 22014405   of which 143247 (0.650697%) are unknown

  \#tokens tgt: 19298591   of which 267266 (1.384899%) are unknown

- dev

  \# tokens src: 69234   of which 586 (0.846405%) are unknown

  \# tokens tgt: 62440   of which 993 (1.590327%) are unknown

- test

  \# tokens src: 69250   of which 143 (0.206498%) are unknown

444/507(0.875740) words were back-substituted

64 words are copied because of no dictionary entry

20170110.2
--------
Experiment of Replace(Limit(5)) for ASPEC-CJ

- training

  \# tokens src: 19298591   of which 259359 (1.343927%) are unknown

  \#tokens tgt: 22014405   of which 139936 (0.635657%) are unknown

- dev

  \# tokens src: 62440   of which 962 (1.540679%) are unknown

  \# tokens tgt: 69234   of which 574 (0.829072%) are unknown

- test

   \# tokens src: 61732   of which 714 (1.156612%) are unknown

224/252(0.888889) words were back-substituted

47 words are copied because of no dictionary entry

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

1366/1424(0.959270) words were back-substituted

76 words are copied because of no dictionary entry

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

- train

   \# tokens src: 28602218   of which 186464 (0.651921%) are unknown

   \# tokens tgt: 26566696   of which 500235 (1.882940%) are unknown

- dev

   \# tokens src: 47164   of which 428 (0.907472%) are unknown

   \# tokens tgt: 44548   of which 654 (1.468079%) are unknown

- test

   \# tokens src: 47666   of which 405 (0.849662%) are unknown

212/248(0.854839) words were back-substituted

15 words are copied because of no dictionary entry

20170118
--------

- train

   \# tokens src: 28792670   of which 218321 (0.758252%) are unknown

   \# tokens tgt: 26609718   of which 651491 (2.448320%) are unknown

- dev

   \# tokens src: 47400   of which 507 (1.069620%) are unknown

   \# tokens tgt: 44633   of which 877 (1.964914%) are unknown

- test

   \# tokens src: 47674   of which 56 (0.117464%) are unknown

20170119
--------
Limit(5)-UNK on ASPEC-EJ

- train

  \# tokens src: 26580737   of which 462681 (1.740663%) are unknown

  \# tokens tgt: 28548693   of which 189053 (0.662212%) are unknown

- dev

  \# tokens src: 44573   of which 605 (1.357324%) are unknown

  \# tokens tgt: 47093   of which 435 (0.923704%) are unknown

401/434(0.923963) words were back-substituted

38 words are copied because of no dictionary entry

20170119.2
----------
Replace(Limit(5)) on ASPEC-EJ

- train

   \# tokens src: 26609718   of which 638618 (2.399943%) are unknown

   \# tokens tgt: 28792669   of which 221700 (0.769988%) are unknown

- dev

   \# tokens src: 44633   of which 864 (1.935787%) are unknown

   \# tokens tgt: 47400   of which 516 (1.088608%) are unknown

855/1006(0.849901) words were back-substituted

152 words are copied because of no dictionary entry

20170119.3
----------

c2c on ASPEC-CJ

20170120
--------
Experiment of Nothing for ASPEC-JC
vocabulary size is 10K-10K

- train

  \# tokens src: 22014405   of which 929524 (4.222344%) are unknown

  \# tokens tgt: 19298591   of which 992949 (5.145189%) are unknown

- dev

  \# tokens src: 69250   of which 3024 (4.366787%) are unknown

  \# tokens tgt: 61732   of which 3054 (4.947191%) are unknown

- test

  \# tokens src: 69234   of which 2958 (4.272467%) are unknown

  \# tokens tgt: 62440   of which 3148 (5.041640%) are unknown

20170128
--------

Limit(5)-UNK + Number on ASPEC-JE

- train

   \# tokens src: 29022875   of which 165754 (0.571115%) are unknown

   \# tokens tgt: 27549041   of which 408175 (1.481631%) are unknown

- dev

   \# tokens src: 47746   of which 397 (0.831483%) are unknown

   \# tokens tgt: 45481   of which 567 (1.246674%) are unknown

- test
  
   \# tokens src: 48124   of which 381 (0.791705%) are unknown

20170128.2
----------

Limit(5)-UNK on ASPEC-JE with 1K voc size

- train

   \# tokens src: 27736676   of which 4574171 (16.491417%) are unknown

   \# tokens tgt: 26252390   of which 5321179 (20.269313%) are unknown

- dev

   \# tokens src: 45970   of which 8136 (17.698499%) are unknown

   \# tokens tgt: 44089   of which 8096 (18.362857%) are unknown

20170129
--------

- train

   \# tokens src: 28792670   of which 6615894 (22.977702%) are unknown
   \# tokens tgt: 26609718   of which 7681950 (28.868964%) are unknown

- dev

   \# tokens src: 47674   of which 12305 (25.810714%) are unknown
   
   \# tokens tgt: 45002   of which 12428 (27.616550%) are unknown

- test

   \# tokens src: 47400   of which 11942 (25.194093%) are unknown

   \# tokens tgt: 44633   of which 12062 (27.024847%) are unknown