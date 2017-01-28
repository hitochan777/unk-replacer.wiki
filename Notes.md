# 2016-12-22
## Used replacement memory to replace word/phrase in a test data

本 篇 `论述 了 使` 孩子 们 `的 “` ...

本 篇 `解说 为了 把` 孩子 们 `， 太郎` ...


I saw a lot of cases where very frequent words like "的" is replaced by ",",
because the replacement "的" ➔ "," appears in the replacement memory. 
To begin with why the replacement like "的" ➔ "," exists?

```
('的', 'ある Ｇｒｏｖｅ') ➔ ('，', '，') freq = 1 
```

We don't want such a common word to be replaced with some other words.
There are basically two ways to handle this problem.

- If a common word is aligned to a phrase which contains unknown words, there stands a high chance that
the alignment is wrong. So we don't use (or first of all, store) these kinds of replacement to memory.
- We only trust replacements that occurred more than a certain threshold.   

## Don't trust word vectors of words that occurs very infrequently.

`/pear/otsuki/freq.mono.large.zh` (15.9M sentences)

 # of types having freq >= 5 is 437672

 (`/loquat/otsuki/model/NMT/ASPEC-JC/treebank/baseline+5000/w2v.large.m5.w5.s100.zh`)

 # of types having freq >= 10 is 257917

`loquat/otsuki/model/NMT/ASPEC-JC/treebank/baseline+5000/w2v.large.m10.w5.s100.zh`)

# 2016/12/24

I ran experiment with small word2vec Chinese model (trained ~2.5M)

# 2016/12/31

Trained word2vec models where min_count > 0:

The model with min_count=5 is located at `/otsuki/model/word2vec/w2v.m5.w5.s100.en`

The model with min_count=10 is located at `/otsuki/model/word2vec/w2v.m10.w5.s100.en`

# 2017/01/17

It turned out that I was using `/loquat/otsuki/model/word2vec/w2v.large.m5.w5.s100.ja` trained by `/orange/otsuki/data/data.mono.big.ja` (22,406,837 lines) for Replace(Limit(5)) and Limit(5)-UNK.
Replace used `/loquat/otsuki/model/NMT/ASPEC-JE/word2vec.model.ja` trained by `/loquat/otsuki/data/NMT/ASPEC-EJ/mono.ja` (52,608,384 lines). Obviously the latter one has more than double the size as the former one.

# 2017/01/28

memory statistics on 20170117.2 (Limit(5)-UNK on ASPEC-JE)


- length == 1
|freq|# of types|>=freq/total|
|----|----------|------------|
|1   |280271    |100|
|2   |26642     |13.86|
|3   |9367      |5.67|
|4   |4405      |2.79|
|5   |2270      |1.44|
|6   |1277      |0.74|
|7   |693       |0.35|
|8   |304       |0.13|
|9   |121       |0.04|
|10  |25        |0.00|
|11  |1         |0.00|


- length > 1

|freq|# of types|>=freq/total|
|----|----------|------------|
|1 |163662|100|
|2 |19151|16.83|
|3 |6953|7.1|
|4 |3266|3.5|
|5 |1842|1.9|
|6 |1005|0.9|
|7 |537|0.4|
|8 |261|0.1|
|9 |91|0.05|
|10| 19|0.01|
|11| 1|0.00|
