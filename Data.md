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

## Intermediate data

### Relevant information
First, we convert StackLite data and get 3 files: `posts.csv` (contains question id, creation date), `post_tag.csv` (contains pairs of <question id, tag id>) and `tags.csv` (contains tag id, tag name).

### Adjacency matrix
Then, we build an adjacency matrix `adj_matrix.txt` from this data. Each row represents a tag and contains information about all tags that share at least one question with our tag. It has the following format:  
`vertex_from: vertex_to1,w1 vertex_to2,w2 ... vertex_tok,wk`  
Each row starts with a vertex number, that this row is describing. Then zero or more space-separated strings come,
each has a destination vertex, followed by a comma, followed by `w(source, dest)` (the number of questions shared by tags with ids `source` and `dest`). Each destination vertex number
must be greater than the source number: we store only higher-than-main-diagonal part of the matrix.  
Example:
```
1: 3517,1
2:
3: 41,1 44,1 54836,1
4: 37043,1 44404,1
6:
7: 33,6 95,1 106,2 228,1 1098,1 1547,4 1906,1 3196,5
```