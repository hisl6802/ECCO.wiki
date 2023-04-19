## Functionality
The create clustergrams functionality creates a clustergram using the [seaborn](https://seaborn.pydata.org/) statistical visualization package. Currently, we allow the user to generate hierarchical clustering solutions using the single, ward, average, and complete linkage functions as well as a wide variety of distance metrics (click on the link provided in the ensemble clustering solutions). Below you can see all of the available options for generating the clustergram. 
 
![ClusterSelectionHomePage](https://user-images.githubusercontent.com/39865746/233198044-34e38761-20e0-4e01-94e4-02bbbc5a9385.PNG)

## Expected Input
The expected input is to input a file with the following format. For data which is not mass spectrometry data the mz and rtmed columns can be placeholders.
![ExpectedInpout](https://user-images.githubusercontent.com/39865746/233200012-c701598c-96f9-44d9-a4e7-9b788bb8b593.PNG)


The first row of the input can contain group identification, and current accepts 6 groups. Colors are automatically assigned in the following order.
![ColorBarOrder](https://user-images.githubusercontent.com/39865746/233199920-8d6c529d-9a00-4d61-aff8-bfed87d7ab4e.png)

## Example output result
![Clustergram](https://user-images.githubusercontent.com/39865746/233200398-4f519654-20a1-4da4-94bc-de4b5ff7d207.png)
