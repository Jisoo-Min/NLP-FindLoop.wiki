## 

We developed this tool to label per each word in sentence using __PyQt5__

code is [here](https://github.com/jiisoo/NLP-FindLoop/blob/master/parameter-identification/Labeling_Tool.py)

# Requirements
* PyQt5

# How to use 

1. Set the name of dataFile we want to label in ```readDB(self)``` function
    * ```self.questions``` is what we will label, and it should be list of sentence(String)

2. This code will generate two json file
    1. __dataset.json__ : ```{"1" : [(w1","0"), ("w2","1"), ..], [] }```
    2. __labelset.json__ : ```{"1" : ["label1", "label2"], "2" : ["label3"]}```

```
def readDB(self):
    # Load file we want to label
    # type of intermediate file(in our case, csv file) doesn't matter
    # But, self.questions should be list of sentence(String)
    questions = pd.read_csv('dataToLabel.csv')
    self.questions = questions["Original_Sentences"].tolist()

    try:
        self.dataset = json.loads(Path('dataset.json').read_text(), encoding='utf-8')
    except:
        self.dataset = {}
    try:
        self.labelset = json.loads(Path('labelset.json').read_text(), encoding='utf-8')
    except:
        self.labelset = {}
```

![](https://github.com/jiisoo/NLP-FindLoop/blob/master/parameter-identification/labeling_tool_screenshot1.png)
![](https://github.com/jiisoo/NLP-FindLoop/blob/master/parameter-identification/labeling_tool_screenshot2.png)