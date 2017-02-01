===== 
ASPEC
===== 

| Method           |   Ja->Zh   |  Zh->Ja   |   Ja->En   |   En->Ja  |
|------------------|:----------:|:---------:|:----------:|:---------:|
| Nothing          |   [30.83](#20161221)    |   [38.82](#20161026.2)   |    [21.10](#20161110)   |  [29.84](#20161118)    |
| [Jean+ 2015]     |  31.56   | 39.48  | 21.68  | 30.33 |
| Char2Char        |  [29.54](#20170113.2)          | [33.79](#20170119.3)  | [20.63](#20170113.3)           | [28.02](#20170117)           | 
| BPE              |   [31.52](#20161224)         |   [39.55](#20161029)   |    [21.50](#20161112)   |  [30.41](#20161121)    |
| Replace          |  [31.39](#20161227)  |   [39.29](#20161209)   |  [21.72](#20161127) |  [29.21](#20161124)    |
| Replace(Limit(5)) |  [32.06](#20170110)  |  [39.81](#20170110.2) | [21.52*](#20170107), [21.71**](#20170118)  | [29.86*](#20170108),[30.03**](#20170119.2)  |
| Limit(5)-UNK        |  [31.66](#20161228)  |          [40.20](#20170104) |   [21.69*](#20170101), [21.74**](#20170117.2)         |  [30.40*](#20170106), [30.94**](#20170119)         |
| Limit(5)-UNK + Number          |            |           |  [TBA](#20170128)  |           |
| [Jean+ 2015] \(10K-10K)          |  [TBA](#20170120)  |   ---    |    ---   |    ---    |
| Limit(5)-UNK \(10K-10K)          |  [TBA](#20170113)  |   ---    |    ---   |    ---    |
| [Jean+ 2015] \(1K-1K)          |  ---- |   ---    |    [TBA](unknown)    |    ---    |
| Limit(5)-UNK (1K-1K)          |  ----  |   ---    |    [TBA](#20170128.2)   |    ---    |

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

\# tokens src: 45002   of which 368 (0.817741%) are unknown

586/774(0.757106) words were back-substituted

57 words are copied because of no dictionary entry

20161127
--------

\# tokens src: 47674   of which 153 (0.320930%) are unknown

411/498(0.825301) words were back-substitute

38 words are copied because of no dictionary entry

20161209
--------

\#tokens src: 61732   of which 416 (0.673881%) are unknown

477/550(0.867273) words were back-substituted

58 words are copied because of no dictionary entry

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

\#tokens src: 69250   of which 211 (0.304693%) are unknown

399/439(0.908884) words were back-substituted

54 words are copied because of no dictionary entry

20161228
--------
Experiment of Limit-UNK

\#tokens src: 69240   of which 377 (0.544483%) are unknown

253/273(0.926740) words were back-substituted

57 words are copied because of no dictionary entry

20170101
--------
Experiment of Limit(5)-UNK for ASPEC-JE

\# tokens src: 47666   of which 352 (0.738472%) are unknown

256/301(0.850498) words were back-substituted

21 words are copied because of no dictionary entry 


20170104
--------
Experiment of Limit(5)-UNK for ASPEC-CJ

\# tokens src: 61717   of which 664 (1.075879%) are unknown

279/302(0.923841) words were back-substituted

33 words are copied because of no dictionary entry

20170106
--------
Experiment of Limit(5)-UNK for ASPEC-EJ

\# tokens src: 44994   of which 609 (1.353514%) are unknown

452/527(0.857685) words were back-substituted

54 words are copied because of no dictionary entry

20170107
--------
Experiment of Replace(Limit(5)) for ASPEC-JE

\# tokens src: 47674   of which 187 (0.392247%) are unknown

374/466(0.802575) words were back-substituted

21 words are copied because of no dictionary entry

20170108
--------
Experiment of Replace(Limit(5)) for ASPEC-EJ

\# tokens src: 45002   of which 363 (0.806631%) are unknown

599/775(0.772903) words were back-substituted

59 words are copied because of no dictionary entry

20170110
--------
Experiment of Replace(Limit(5)) for ASPEC-JC

\#tokens src: 69250   of which 199 (0.287365%) are unknown

392/451(0.869180) words were back-substituted

54 words are copied because of no dictionary entry

20170110.2
--------
Experiment of Replace(Limit(5)) for ASPEC-CJ

\# tokens src: 61732   of which 545 (0.882848%) are unknown

357/421(0.847981) words were back-substituted

30 words are copied because of no dictionary entry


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

\# tokens src: 47666   of which 330 (0.692317%) are unknown

276/323(0.854489) words were back-substituted

32 words are copied because of no dictionary entry

20170118
--------

\# tokens src: 47674   of which 151 (0.316734%) are unknown

417/502(0.830677) words were back-substituted 

34 words are copied because of no dictionary entry

20170119
--------
Limit(5)-UNK on ASPEC-EJ

\# tokens src: 44995   of which 584 (1.297922%) are unknown

491/553(0.887884) words were back-substituted

63 words are copied because of no dictionary entry

20170119.2
----------
Replace(Limit(5)) on ASPEC-EJ

\# tokens src: 45002   of which 363 (0.806631%) are unknown

597/775(0.770323) words were back-substituted

58 words are copied because of no dictionary entry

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

tokens src: 48124   of which 297 (0.617156%) are unknown


20170128.2
----------

Limit(5)-UNK on ASPEC-JE with 1K voc size


20170129
--------

- test

   \# tokens src: 47400   of which 11942 (25.194093%) are unknown

   \# tokens tgt: 44633   of which 12062 (27.024847%) are unknown