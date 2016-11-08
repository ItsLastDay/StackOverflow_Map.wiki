## Work in progress:
 - Investigate the nearest neighbor computation. Why it has different neighbor sets for different conversion functions? How much do we want to have vertices spreaded? Is it normal to have shortest path being more optimal through another vertex in our problem?  
Example neighbor matrix fragment: `0: 5,8.41118 16,10.0779 254,10.3862`  
Example original matrix fragment: `1: 2,1424 3,2792 5,773`  
100 / ln(773) != 8.41118.
 - Explore the convergence of t-SNE on the full graph. Can we use something other than gradient descend? Can we 
tweak our edge conversion function to give more "convenient" results? What is wrong with current approach?  
We can use multiple-map t-SNE, as suggested by its author, to visualize such "clustered" data.
 - Speed up visualization of the full graph. I guess [d3-tile](https://github.com/d3/d3-tile) will be useful. We may want to display tag names only when zoom is small enough, otherwise we'll use the most frequent (by number of questions) tag of the neighbors.

## Ideas
 - Our problem is really similar to "given n authors and k papers by them, visualize all authors based on co-authorship of papers". This problem is known and has some research - we could use it;  
 - We can use heat map (i.e. add color to a scatterplot) based on 
   * number of posts by tag
   * value added to gradient by this tag;
 - We can visualize some intermediate iterations of t-SNE (only for small matrix?)