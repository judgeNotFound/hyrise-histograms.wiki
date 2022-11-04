# Research on Histograms

## What are Histograms?
Histograms show the distribution of data. For that, data is put into "buckets". Buckets partition the range interval into smaller ranges. Over each bucket an aggregate is computed, in this case the aggregate is the number of value in each bucket. 

This is used for the optimizer to find the most suitable execution order for a query. A perfectly exact histogram allows the optimizer to find the data, which can be eliminated early in an execution tree. The execution tree can then be reordered in a way, that eliminates large data early on and reduces thereby the overall runtime.

## Types of Histograms

