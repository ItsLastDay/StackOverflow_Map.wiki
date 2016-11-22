This page elaborates on what data we use and how do we process it.

## Overview
[Stack Overflow](http://stackoverflow.com/) is a question-and-answer website for programming-related questions. Each question has one or more [tags](http://stackoverflow.com/tags) associated with it.  
We consider two tags _related_ if they are assigned to the same question. The more questions are shared between two particular tags, the more they are related. What we do is:
  - obtain information about questions and tags from Stack Overflow;
  - leave only relevant information for our problem (number of questions shared by any two tags);
  - convert this information so that t-SNE can be applied to it.

## Raw data
Stack Overflow database is fairly accessible for data scientists.
There is a .torrent [dump](https://archive.org/details/stackexchange) of Stack Exchange data (i.e. all sites under Stack Exchange umbrella, including Stack Overflow), which is updated 
approximately bi-yearly. It is a snapshot of some particular database state. We could use it for our analysis.   

But hopefully, there is a github repository called [StackLite](https://github.com/dgrtwo/StackLite), that provides minified version of the 
dump. That version contains mostly question metadata, which is sufficient for our needs (because it includes relationships between tags and questions). 

We download two files from StackLite (`questions.csv.gz` and `question_tags.csv.gz`) and store them in `raw` folder.