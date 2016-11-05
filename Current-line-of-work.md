## Work in progress:
 - Investigate the nearest neighbor computation. Why it has different neighbor sets for different conversion functions? How much do we want to have vertices spreaded? Is it normal to have shortest path being more optimal through another vertex in our problem?  
Example neighbor matrix fragment: `0: 5,8.41118 16,10.0779 254,10.3862`  
Example original matrix fragment: `1: 2,1424 3,2792 5,773`  
100 / ln(773) != 8.41118.
 - Explore the convergence of t-SNE on the full graph. Can we use something other than gradient descend? Can we 
tweak our edge conversion function to give more "convenient" results? What is wrong with current approach?
 - Speed up visualization of the full graph. I guess [d3-tile](https://github.com/d3/d3-tile) will be useful. We may want to display tag names only when zoom is small enough, otherwise we'll use the most frequent (by number of questions) tag of the neighbors.