# Ensemble clustering
The main goal of this GUI is to allow users to quickly generate and run a wanted ensemble clustering solution. Ensemble clustering is a method in which combines multiple clustering solutions into a single combined final clustering solution, allowing for a consensus to be reached on the best groupings in a given data set. In this GUI we allow users to create ensembles of hierarchical clustering solutions.   

## Functionality
Users can build their own ensembles of hierarchical clustering solutions by first selecting up to 4 linkage functions (ward, single, complete, average), and 10 distance functions (**NOTE:** Ward only allows for euclidean distance, this is handled by GUI). After which the ensemble is automatically generated, once the user has selected scaling, transformation, colormap, and processing parameters. Currently, we recommend the running of a Minimum spanning tree clustering optimization prior to performing an ensemble clustering. However, future work will improve upon validation methods. 

## Example Output
The red-dashed boxes represent the data objects that clustered together in all of the clustering solutions evaluated, and the color bar represents the percentage of time data objects cluster together. 
 

![EnsembleClustergram01](https://github.com/hisl6802/ECCO/assets/39865746/f8ac4256-7e36-44da-9666-ac621e231be4)
