is13 <br/>
&nbsp;  ㄴdata <br/>
&nbsp;  ㄴexamples <br/>
&nbsp;  ㄴmetrics <br/>
&nbsp;  ㄴrnn <br/>
&nbsp;  ㄴutils <br/>

### Folder description
1. data : load data
2. examples : run code for elman-RNN and jordan-RNN
3. metrics : compute accuracy
4. rnn : set model for elman-RNN and jordan-RNN
5. utils : suffle list, do minibatch, and get window-size words
### How to run the Code
(This code is written, based on [is13](https://github.com/mesnilgr/is13))

In parent folder of root directory <br/><br/>
Run Elman-RNN<br/>
```shell
python3 is13/examples/elman-forward.py
```

Run Jordan-RNN<br/>
```shell
python3 is13/examples/jordan-forward.py
```

