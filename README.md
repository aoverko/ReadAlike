# ReadAlike
Machine Learning term project that recommends a book similar to one that the user previously read.

### Key Information
* Gaussian Mixture Model used to cluster data according to Main Genres, Author, and Rating.
* Soft clustering approach in case a book fits into an intersection of clusters.
* Note: predictors for this model only include the Main Genre and Rating.
* (Sub-Genres had to be dropped as their encoding made the process too computationally heavy).
* Calculates the recommendation using Euclidean Distances.
