https://github.com/albertauyeung/python-crf-named-entity-recognition

# Conditional Random Field (CRF) 

* First Proposal
    * Lafferty et al.(http://repository.upenn.edu/cgi/viewcontent.cgi?article=1162&context=cis_papers)
* Type of __probabilistic graphical model__ that can be used to model __sequential data__
* Steps
    1. Design a set of __feature functions__ to extract features for each word in a sentence.
    2. During model training, CRF will determine the weights of different feature functions that will __maximize the likelihood__ of the labels in the training data.

# Dataset

* Using our Labeling Tool, we labeled each word in a sentence.
* Each sentence was labeled in the form of list of tuples as shown below.

`[('Given', 'X'),('an', 'X'),('array', 'B-param'),('of', 'I-param'),('scores,', 'I-param'),
 ('return', 'X'),('true', 'X'),('if', 'X'),('each', 'X'),('score', 'X'),
('is', 'X'),('equal', 'X'),('or', 'X'),('greater', 'X'),('than', 'X'),
 ('the', 'X'),('one', 'X'),('before.', 'X')`
