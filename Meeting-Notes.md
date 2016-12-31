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