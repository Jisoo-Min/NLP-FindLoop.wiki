# Airline Travel Information System(ATIS) dataset 
It is used in the [paper](http://www.iro.umontreal.ca/~lisa/pointeurs/taslp_RNNSLU_final_doubleColumn.pdf).


### In train-set (4978 data. On the other hand, test-set has 893)

1. Query<br/>
Each word is assigned an index with one-hot encoding
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/train_query.png" width="65%">

<br/>
<br/>

2. Slots<br/>
Each slot name is mapped to a number. Each word in queries has corresponding slot ID.
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/train_slots.png" width="60%">
 
<br/>
<br/>

3. Intent<br/>
We did not use this data. Intent explains a purpose of query.
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/train_intent.png" width="10%">


## In dicts 

1. Slots (labels2idx)
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/dict_slots1.png" width="30%">
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/dict_slots2.png" width="30%">

<br/>
<br/>

2. Vocabulary (word2idx)
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/dict_voca1.png" width="17%">
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/dict_voca2.png" width="17%">

<br/>
<br/>

3. Intent (ne2idx)
<img src="https://github.com/jiisoo/NLP-FindLoop/blob/wiki/wiki/picture/dict_intent.png" width="30%">