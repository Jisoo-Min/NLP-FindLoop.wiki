We crawled learning dataset from [codingbat](http://codingbat.com).  
dataset and code is [here](https://github.com/jiisoo/NLP-FindLoop/tree/master/Crawling).  

## To run code
crawling code is made with nodejs. below is environment setting commands.  
1. install nodejs(we use node-12.0.10), npm  
2. go to Crawling directory with terminal or cmd, and type below.  
```shell
npm install
```
3. run code with below command
```shell
nodejs ./crawling_codingbat.js
```

## Code structure
crawl_chapter() is crawling problem list from codingbat chapter page.  
chapter page example is [here](https://codingbat.com/java/Warmup-1)  
crawl_prob() is crawling problem description from codingbat problem page.  
problem page example is [here](https://codingbat.com/prob/p187868)  

## Crawled dataset
Dataset we crawled is saved as .csv file, and we uploaded [here](https://github.com/jiisoo/NLP-FindLoop/tree/master/Crawling)  

