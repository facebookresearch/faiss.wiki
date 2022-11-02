In this page, we reference example use cases for Faiss, with some explanations. 
The examples will most often be in the form of Python notebooks. 

## Implementing an evolving IVF dataset 

This script demonstrates how to add/remove elements from an IVF dataset in a rolling fashion. The key is to use a Hashtable as DirectMap type and remove with IDSelectorArray. Removal cost is then proportional to the number of elements to remove instead of number of elements in the dataset.

[demo_rolling_dataset.ipynb](https://gist.github.com/mdouze/430a67fbe0937482a1fd537e14c51af0#file-demo_rolling_dataset-ipynb)


## Fast indexing of 2M vectors for max inner product search

This script demonstates how to speed up a recommendation system.
Conceptually, the queries vectors are users and the database vectors are items to recommend. The metric to "compare" them is maximum inner product, ie. which item is the most relevant for each user.
There is a real-time constraint for this use case (should be returned in < 5 ms) and the accuracy should be as high as possible.

[recommendation_2M.ipynb](https://gist.github.com/mdouze/eedf3d9afe78d09e5ee42e1931052b05#file-recommendation_2m-ipynb)

## Limited size clustering 

This script demonstrates how to do a k-means variant where in addition the clusters are constrained to contain no more than a maximum number of points.

[limited_size_clustering.ipynb](https://gist.github.com/mdouze/9126b72eb9a4b8bd6f624e20649edf73#file-limited_size_clustering-ipynb)
