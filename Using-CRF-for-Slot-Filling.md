referece : [albertauyeung/python-crf-named-entity-recognition](https://github.com/albertauyeung/python-crf-named-entity-recognition) <br>
code : [CRF.ipynb](https://github.com/jiisoo/NLP-FindLoop/blob/master/parameter-identification/CRF.ipynb)
# Conditional Random Field (CRF) 

* First Proposal : [Lafferty et al.](http://repository.upenn.edu/cgi/viewcontent.cgi?article=1162&context=cis_papers)
* Type of __probabilistic graphical model__ that can be used for __sequential labeling__, which is needed for Slot Filling

# Dataset

* Using our Labeling Tool, we labeled each word in a sentence.
* Each sentence was labeled in the form of list of tuples as shown below.

`[('Given', 'X'),('an', 'X'),('array', 'B-param'),('of', 'I-param'),('scores,', 'I-param'),
 ('return', 'X'),('true', 'X'),('if', 'X'),('each', 'X'),('score', 'X'),
('is', 'X'),('equal', 'X'),('or', 'X'),('greater', 'X'),('than', 'X'),
 ('the', 'X'),('one', 'X'),('before.', 'X')`

# Feature Function 

* Define set of Feature Functions before training CRF, to extract features for each word.
* Feature Examples
    * word, POS, upper/lower case, ...
* You can configure Feature Functions in `word2features(doc, i)` method

# [__pycrfsuite__](https://github.com/scrapinghub/python-crfsuite/tree/master/pycrfsuite)

__Import__

``` 
import pycrfsuite 
```

__Training__

```
trainer = pycrfsuite.Trainer(verbose=True)

# Training set
for x, y in zip(X_train, y_train):
    trainer.append(x, y)

# Parameter Setting
trainer.set_params({ 
    'c1' : 0.1,
    'c2' : 0.01,
    'max_iterations' : 200,})

trainer.train('crf.model')
```

__Prediction__

```
tagger = pycrfsuite.Tagger()
tagger.open('crf.model')
y_pred = [tagger.tag(xseq) for xseq in X_test]
```
