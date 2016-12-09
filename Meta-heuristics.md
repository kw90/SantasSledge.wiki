# Comparison of Meta-heuristic Approaches for Large-scale Vehicle Routing Problems

## Quotes
The most used local search based meta-heuristic is the Tabu Search – or TS in short – developed by Glover in 1986 and ever since heavily researched, reused and altered by others, e.g. a parallel Tabu Search by Taillard (1993). Most of the solutions to the 14 classic instances found in the early 1990’s had still not been improved in 2005 according to Pisinger
and Röpke (2007). (Snoeys, 2014)

The ant colony optimization, even though it is also known to be a population based heuristic, is a good example of a learning algorithm, as are neural networks, but the latter has not been applied that often to the VRP, due to the mixed success (Laporte, 2009). (Snoeys, 2014)

Baker and Ayechew (2003) compare the application of the pure GA to a hybrid form with neighborhood search methods. Their findings are that although the TS and Simulated Annealing outperform the pure GA, a hybrid form such as the one he implemented proved to be competitive both in computational time as in solution quality. (Snoeys, 2014)

## Cooperative parallel meta-heuristic for the capacitated vehicle routing problem
With Tabu-Search meta-heuristic as example (method could also be used with other heuristics):
Multiple tabu search (TS) threads are run in parallel to address a given CVRP instance. Some of the TS threads are designated to concentrate on intensification while the others are assigned to pursue diversification. These threads communicate asynchronously through a common solution pool.

![Framework of cooperative parallel metaheuristic](https://i.imgur.com/3S6Rzp4.png)

_Framework of cooperative parallel metaheuristic_

### Solution pool algorithm
```pseudo
Initialize TS threads and the solution pool;
while termination condition not met
  Solution pool
    Receives solutions;
    Clusters solutions;
    Selects and sends solutions back;
  Each TS thread asynchronously
    Performs the search;
    Sends best found solution to the solution pool;
    Receives new solution to start from;
end while
Return best feasible solution
```

To explore a search space effectively and efficiently, a metaheuristic approach should be able to both intensively investigate the areas of the search space displaying high quality solutions, and to move to unexplored areas of the search space when necessary. These goals are usually achieved by intensification and diversification mechanisms of the metaheuristic. Intensification is to carefully search the neighborhood of elite solutions while diversification encourages the search process to generate solutions that differ from those seen before. (Jin, Crainic, & Løkketangen, 2014)

See paper [2] for further details about the clustering of the solutions. Basically it is used to group similar solutions together (same edges) which can be used for guiding the selection of solutions for the threads. This way the intensification and diversification process can be pursued effectively. (Jin, Crainic, & Løkketangen, 2014)

## Interpretation
[TBC]

[[1] Snoeys, C. (2014). Comparison of Meta-heuristic Approaches for Large-scale Vehicle Routing Problems (Master thesis). GHENT UNIVERSITY.](http://lib.ugent.be/fulltxt/RUG01/002/165/037/RUG01-002165037_2014_0001_AC.pdf)

[[2] Jin, J., Crainic, T. G., & Løkketangen, A. (2014). A cooperative parallel metaheuristic for the capacitated vehicle routing problem (April 2014 ed., Vol. 44, Computers & Operations Research). Elsevier.
Pages: 33–4](http://www.sciencedirect.com/science/article/pii/S0305054813002992)