
## Functionality
- Skyler identifies the coarsest abstract graph structure underlying a point cloud, and modells it. Currently, we are restricted to graphs with linear edges which satisfy conditions detailed below. 


### Obtaining Abstract Structure

As input Skyler accepts a point cloud, as an $d \times n$ array, a parameter $\varepsilon$, an inner radius, an outer radius, and an angle condition. The parameter $\varepsilon$ is the same paramter such that the point cloud is an $\varepsilon$-sample of an embedded graph $|G|$. The radii and angle condition are realted to assumptions on the embedding of $|G|$, and their derivations can be found in (DGC ARTICLE I HOPE). To obtain the abstract graph $G$, run 

```julia
structure = skyler(points, sample_epsilon, angle_condition, inner_radius, outer_radius, vertex_threshold, edge_threshold, out="struct")
```

which returns a data frame `partition` and an array `boundaries`.

The columns of `partition` are as follows: the first is an (arbitrary) index of the strata a point as been assocaited to, the second is the dimension of said strata, and the rest are the coordinates of the point. The array `boundaries` is a list of simplicies given by their vertices (i.e for a vertex it just lists the vertex number, and for edges it is a pair).

### Modeling the Embedding

To model the underlying structure, use 

```julia
vertex_locations = structure= skyler(points, sample_epsilon, angle_condition, inner_radius, outer_radius, vertex_threshold, edge_threshold)
```

which returns an $d \times n_v$ array, where $n_v$ is the number of vertices detected, with each column a modelled vertex location.

