===== 
ASPEC
===== 

| Method           |   Ja->Zh   |  Zh->Ja   |   Ja->En   |   En->Ja  |
|------------------|:----------:|:---------:|:----------:|:---------:|
| Nothing          |   [34.44](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161221)    |   42.57   |    22.85   |  [32.61](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161118)    |
| [Jean+ 2015]     |   35.39    |           |            |  33.16    | 
| Char2Char        |            |           |            |           | 
| BPE              |   [34.82](https://github.com/hitochan777/replacer/wiki/Experimental-Results#20161224)         |   43.93   |    23.56   |  34.23    |
| Replace          |            |   43.07   |    23.97   |  32.79    |
| All-UNK          |            |           |            |           |
| All-BPE          |            |   43.39   |            |           | 
| Limit-UNK        |            |           |            |           |
| Limit-BPE        |            |           |            |           |

※ For Replace, only Zh➔Ja limited word2vec search space to K most frequent words in the vocabulary. 

20161118
--------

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

20161228
--------
Experiment of Limit-UNK