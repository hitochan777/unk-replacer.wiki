===== 
ASPEC
===== 

| Method           |   Ja->Zh   |  Zh->Ja   |   Ja->En   |   En->Ja  |
|------------------|:----------:|:---------:|:----------:|:---------:|
| Nothing          |   [34.44](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161221)    |   [42.57](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161026.2)   |    [22.85](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161110)   |  [*32.64](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161118)    |
| [Jean+ 2015]     |   35.34  | 43.43  |  23.58  | *33.19 |
| Char2Char        |  [20170113.2](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170113.2)          |           | [20170113.3](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170113.3)           | [20170117](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170117)           | 
| BPE              |   [34.82](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161224)         |   [43.93](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161029)   |    [23.56](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161112)   |  [*34.16](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161121)    |
| Replace          |  [34.76](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161227)  |   [43.08](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161209)   |    [23.94](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161127)   |  [32.81](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161124)    |
| Replace(Limit(5))          |  [*35.11](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170110)  |  [*43.16](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170110.2)         |   [23.75](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170107)     | [*32.98](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170108)  |
| Limit(5)-UNK        |  [35.07](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161228)  |          [43.30](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170104) |   [23.42](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170101)         |  [*33.19](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170106)         |
| Limit(5)-UNK + Number          |            |           |            |           |
| Limit(5)-UNK + 語尾分割          |            |           |            |           |
| Limit(5)-UNK (10K-10K)          |  [*33.84](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20170113)  |           |            |           |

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

20161127
--------
- 266/648(0.410494) words were back-substituted
- 72 words are copied because of no dictionary entry

Attention is not good??
This statistics is somewhat inaccurate because it does not take into account the replaced words which are translated to UNK symbols. 

20161209
--------
627/727(0.862448) words were back-substituted 
187 words are copied because of no dictionary entry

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

485/585(0.829060) words were back-substituted

162 words are copied because of no dictionary entry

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

Raw: bleu:33.760326%    41818/61825[67.639304%] 24310/59718[40.707994%] 15256/57611[26.481054%] 9889/55506[17.816092%] size of cand/ref: 61825/61732[1.001507]

200/225(0.888889) words were back-substituted

27 words are copied because of no dictionary entry 

20170101
--------
Experiment of Limit(5)-UNK for ASPEC-JE

- training

  \# tokens src: 28602218   of which 195511 (0.683552%) are unknown

  \#tokens tgt: 26570723   of which 508796 (1.914875%) are unknown

- dev

  \# tokens src: 47164   of which 446 (0.945637%) are unknown

  \# tokens tgt: 44549   of which 669 (1.501717%) are unknown

162/221(0.733032) words were back-substituted

11 words are copied because of no dictionary entry

20170104
--------
Experiment of Limit(5)-UNK for ASPEC-CJ

- training

  \# tokens src: 19281936   of which 222478 (1.153816%) are unknown

  \#tokens tgt: 21973647   of which 125520 (0.571230%) are unknown

- dev

  \# tokens src: 62361   of which 838 (1.343789%) are unknown

  \# tokens tgt: 69110   of which 492 (0.711909%) are unknown

204/230(0.886957) words were back-substituted

8 words are copied because of no dictionary entry

20170106
--------
Experiment of Limit(5)-UNK for ASPEC-EJ

- training

  \# tokens src: 26583837   of which 466828 (1.756060%) are unknown

  \#tokens tgt: 28548689   of which 195388 (0.684403%) are unknown

- dev

  \# tokens src: 44583   of which 619 (1.388422%) are unknown

  \# tokens tgt: 47093   of which 461 (0.978914%) are unknown

341/427(0.798595) words were back-substituted

23 words are copied because of no dictionary entry

20170107
--------
Experiment of Replace(Limit(5)) for ASPEC-JE

- training

  \# tokens src: 28792670   of which 224207 (0.778695%) are unknown

  \#tokens tgt: 26609718   of which 657775 (2.471935%) are unknown

- dev

  \# tokens src: 47400   of which 523 (1.103376%) are unknown

  \# tokens tgt: 44633   of which 888 (1.989559%) are unknown

126/182(0.692308) words were back-substituted

7 words are copied because of no dictionary entry

20170108
--------
Experiment of Replace(Limit(5)) for ASPEC-EJ

- training

  \# tokens src: 26609718   of which 640974 (2.408797%) are unknown

  \#tokens tgt: 28792666   of which 225863 (0.784446%) are unknown

- dev

  \# tokens src: 44633   of which 874 (1.958192%) are unknown

  \# tokens tgt: 47400   of which 531 (1.120253%) are unknown

Used KNMT with nb_step_ratio = 2.0
180/251(0.717131) words were back-substituted
24 words are copied because of no dictionary entry

20170110
--------
Experiment of Replace(Limit(5)) for ASPEC-JC

- training

  \# tokens src: 22014405   of which 143247 (0.650697%) are unknown

  \#tokens tgt: 19298591   of which 267266 (1.384899%) are unknown

- dev

  \# tokens src: 69234   of which 586 (0.846405%) are unknown

  \# tokens tgt: 62440   of which 993 (1.590327%) are unknown

123/160(0.768750) words were back-substituted

19 words are copied because of no dictionary entry

20170110.2
--------
Experiment of Replace(Limit(5)) for ASPEC-CJ

- training

  \# tokens src: 19298591   of which 259359 (1.343927%) are unknown

  \#tokens tgt: 22014405   of which 139936 (0.635657%) are unknown

- dev

  \# tokens src: 62440   of which 962 (1.540679%) are unknown

  \# tokens tgt: 69234   of which 574 (0.829072%) are unknown

119/142(0.838028) words were back-substituted
7 words are copied because of no dictionary entry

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

20170113.2
----------

20170113.3
----------

20170117
----------