# 2016-12-22
## What I have done
- Used replacement memory to replace word/phrase in a test data

本 篇 `论述 了 使` 孩子 们 `的 “` ...

本 篇 `解说 为了 把` 孩子 们 `， 太郎` ...


I saw a lot of cases where very frequent words like "的" is replaced by ",",
because the replacement "的" ➔ "," appears in the replacement memory. 
To begin with why the replacement like "的" ➔ "," exists?

```
('的', 'ある Ｇｒｏｖｅ') ➔ ('，', '，') freq = 1 
```

`/pear/otsuki/freq.mono.large.zh` (15.9M sentences)

 # of types having freq >= 5 is 437672

 (:code:`/loquat/otsuki/model/NMT/ASPECJC/treebank/baseline+5000/w2v.large.m5.w5.s100.zh`)

 # of types having freq >= 10 is 257917

`loquat/otsuki/model/NMT/ASPECJC/treebank/baseline+5000/w2v.large.m10.w5.s100.zh`)

