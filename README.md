# Crime Hotspot Clustering with DBSCAN

Finding spatial structure in crime data with clustering based on density.

## What the notebook does

The notebook loads a sample of 15,000 NYC crime records, each with latitude, longitude, an offense description, and a complaint date. After a quick inspection for missing values, it keeps the two coordinate columns and standardizes them, which matters for DBSCAN since the algorithm works on raw distances.

DBSCAN is then run with an eps of 0.3 and a minimum of 15 points per cluster. Unlike K-Means, DBSCAN needs no preset number of clusters and can mark low-density points as noise. The resulting structure is visualized two ways: a PCA projection to two dimensions and a t-SNE embedding on a subsample for a nonlinear view. Cluster quality is measured with the silhouette score (computed with noise points excluded), and the notebook finishes with a summary of cluster sizes and an interpretation helper that describes each group.

## Results

With these settings DBSCAN found 2 clusters with a silhouette score of 0.35: one dominant cluster containing 14,784 of the 15,000 points, a second group of 212 points geographically separated from the rest, and only 4 noise points. In other words, at this eps nearly all of the city merges into a single dense region, which is itself an instructive result: on standardized citywide coordinates, the eps radius controls everything, and finding neighborhood-level hotspots requires a much smaller value. The notebook documents this sensitivity rather than a tuned multi-hotspot map.

## Tech

Python, scikit-learn, pandas, matplotlib / seaborn

## Notes

Nearly all points merged into one cluster because an eps of 0.3 on standardized citywide coordinates covers such a wide radius that the whole dense urban core connects into one region. The biggest limitation is that untuned eps value. Sweeping smaller eps values with a k-distance plot would reveal real neighborhood hotspots. This hotspot mapping can be used in police patrol planning and city resource allocation.
