# Articles
1. [VP trees: A data structure for finding stuff fast](http://stevehanov.ca/blog/index.php?id=130)  
An article, from which `bhtsne`'s implementation of Vantage Point trees originates;
2. [How to use t-SNE effectively](http://distill.pub/2016/misread-tsne/)  
Article talks about common pitfalls when interpreting t-SNE results:  
  * perplexity really matters;
  * cluster sizes on a plot mean nothing;
  * distance between clusters means nothing;
  * **random noise doesn't always look random**;
  * observed shapes are not reliable.

# Videos

1. [Design at Large - Laurens van der Maaten, Visualizing Data Using Embeddings](https://www.youtube.com/watch?v=EMD106bB2vY).  
Interesting points: 
 * PCA preserves global structure, while t-SNE aims local structure (nearest neighbours);
 * Student-t distribution permits us to place dissimilar points farther on the map;
 * we can use t-SNE to evaluate our machine learning feature design (i.e. features for similar objects are similar);
 * we can use t-SNE to observe data weaknesses (e.g. denormalization);
 * matrix factorization is used (in machine learning), because it allows compact representation of data, plus
we can use matrix rows as points;
 * in order to plot **co-authorship or synonim data we can use multiple maps t-SNE**. The number of maps
can be choosed by the value of KL divergence as a function of number of maps;
 * larger datasets can have perplexity higher than 50.


# Research Papers

## Studied
1. [Maaten L., Hinton G. Visualizing data using t-SNE //Journal of Machine Learning Research. – 2008.](http://www.jmlr.org/papers/volume9/vandermaaten08a/vandermaaten08a.pdf)
2. [Van Der Maaten L. Accelerating t-SNE using tree-based algorithms //Journal of machine learning research. – 2014.](http://www.jmlr.org/papers/volume15/vandermaaten14a/source/vandermaaten14a.pdf)


## Viewed
1. [Hinton G. E., Roweis S. T. Stochastic neighbor embedding //Advances in neural information processing systems. – 2002.](http://machinelearning.wustl.edu/mlpapers/paper_files/AA45.pdf)
2. [Yang Z., Peltonen J., Kaski S. Optimization Equivalence of Divergences Improves Neighbor Embedding //ICML. – 2014.](http://www.jmlr.org/proceedings/papers/v32/yange14.pdf)  
They prove something related to "equality" of graph- and point-visualization approaches, and give examples of performance of t-SNE with respect to graph visualization (in context of their ws-SNE approach superiority).
3. [Biuk-Aghai R. P. Visualizing co-authorship networks in online Wikipedia //2006 International Symposium on Communications and Information Technologies. – IEEE, 2006.](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.699.8448&rep=rep1&type=pdf)


## To read
1. [Venna J. et al. Information retrieval perspective to nonlinear dimensionality reduction for data visualization //Journal of Machine Learning Research. – 2010.](http://jmlr.org/papers/volume11/venna10a/venna10a.pdf)
2. [Vladymyrov M., Carreira-Perpinan M. Partial-Hessian strategies for fast learning of nonlinear embeddings //arXiv preprint arXiv:1206.4646. – 2012.](http://machinelearning.wustl.edu/mlpapers/paper_files/ICML2012Vladymyrov_199.pdf)  

### On visualizing clustered overlapping data
3. [Vihrovs J. et al. An inverse distance-based potential field function for overlapping point set visualization //Information Visualization Theory and Applications (IVAPP), 2014 International Conference on. – IEEE, 2014.](https://www.researchgate.net/profile/Valdis_Krebs/publication/286317129_An_inverse_distance-based_potential_field_function_for_overlapping_point_set_visualization/links/566b153208aea0892c4be9af.pdf)
4. [Santamaría R., Therón R. Overlapping clustered graphs: co-authorship networks visualization //International Symposium on Smart Graphics. – Springer Berlin Heidelberg, 2008.](https://pdfs.semanticscholar.org/0ddc/35863eb5d7028f4b5be99312f3b20d2a1b01.pdf)
5. [Vehlow C., Beck F., Weiskopf D. The state of the art in visualizing group structures in graphs //Eurographics Conference on Visualization (EuroVis)-STARs. – 2015.](http://www.corinna-vehlow.com/wp-content/uploads/2015/08/Vehlow_2015_Eurovis15_STAR-Visualizing-Group-Structures-in-Graphs.pdf)


## Related to project structure and Python
0. [Sharing Your Side Projects Online](https://www.youtube.com/watch?v=uRul8QdYvqQ) and [Good Enough Practices for Scientific Computing](https://swcarpentry.github.io/good-enough-practices-in-scientific-computing/)  
  * include runnable examples (and walk-throughs). Jupyter notebooks even allow .js code inside;
  * README should provide: context for a project, build instructions, limitations, example output;
  * you should provide a test (small) data set for user to work on, so that he/she is sure the environment is ok;
  * you should provide explicit dependencies (`requirements.txt`);
  * `import click` - with this you can make CLI interface;
  * `make` is ok even for non-C++ commands;
  * always engineer: nice variable names, separated functions, etc.
1. [Generators: The Final Frontier](https://www.youtube.com/watch?v=5-qadlG7tWo)
2. [Stop Writing Classes](https://www.youtube.com/watch?v=o9pEzgHorH0)
3. [Cookiecutter Data Science](http://drivendata.github.io/cookiecutter-data-science/) project structure.  
  * `src` and `data` folders;
  * `visualization` folder inside `src`;
  * analysis is a DAG, so [make](https://bost.ocks.org/mike/make/) is a good choice;
  * data is immutable, always include raw data (or at least give a script to obtain it). 

## Related to deploying and performance of the server
1. [Understanding resource timing](https://developers.google.com/web/tools/chrome-devtools/network-performance/understanding-resource-timing): how to interpret timings in chrome developer panel. It says that only 6 images can be concurrently downloaded from a single web-server in HTTP/1.1 manner. So we need to do HTTP 2.0;
2. [Guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-with-http-2-support-on-ubuntu-16-04) on how to set up NGINX with http2 support.