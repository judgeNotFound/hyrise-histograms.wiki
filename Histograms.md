# Research on Histograms

## What are Histograms?
Histograms show the distribution of data. For that, data is put into "buckets". Buckets partition the range interval into smaller ranges. Over each bucket an aggregate is computed, in this case the aggregate is the number of value in each bucket. 

This is used for the optimizer to find the most suitable execution order for a query. A perfectly exact histogram allows the optimizer to find the data, which can be eliminated early in an execution tree. The execution tree can then be reordered in a way, that eliminates large data early on and reduces thereby the overall runtime.

## Partition Classes

There are two partition classes, which define how buckets look like:
- **Serial Histograms**: Buckets are not limited in size; Buckets represent "groups" of elements of data
- **End-Biased**: Buckets are singleton, i.e., contain only a single element. 

Most Histograms in practice are serial Histograms

## Types of Histograms

- **Trivial Histogram**
  - End-Biased
  - Each Bucket holds a single value
- **Equi Sum**
  - "Equal Sum" [of buckets ranges | of bucket aggregates]
  - is either Equi Width or Equi Height

- **Equi Width**
  - Serial
  - Aggregate over each Bucket is the same

![Equi Width Example](https://raw.githubusercontent.com/wiki/rrcomtech/hyrise-histograms/img/equi-width-example.png)

- **Equi Height**
  - Serial
  - Buckets hold partitions of the data range

![Equi Height Example](https://raw.githubusercontent.com/wiki/rrcomtech/hyrise-histograms/img/equi-height-example.png)

- **Spline Based**
  - Serial
  - inspired by piece-wise linear approximation
  - Problem: Requires to solve *optimal know placement* problem (does not have an efficient solution)
- **V-Optimal**
  - Idea: Group similar values
  - Reduce variance within a single bucket
    - Find partitioning, where the sum of all variances across all buckets is minimized
    - Minimizing the sum, means minimizing the average variance
  - optimal histograms for estimating the result size of most queries
  - computing the optimal bucket partitioning is very expensive
    - impractical and not usable

![V-Optimal Histogram](https://www.researchgate.net/profile/Dariusz-Augustyn/publication/263377340/figure/fig3/AS:296084908855305@1447603551193/Classical-V-optimal-histogram-shown-along-the-X-distribution-support-the-number-of.png)