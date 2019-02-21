This wiki is under construction and will be updated frequently. Some of the answers might not be complete yet.

#### Which algorithm to choose for indexing?

At first: Both algorithms will build the exact same indexing. GenMap offers two algorithms for suffix array construction (needed for building the FM index) with different resource requirements and running times.

In terms of running time Skew7 (`-A skew`) performs much betterfor repetitive data, but most of the algorithm is not parallelized. Radixsort (`-A radix`) however is fully parallelized but is not recommended for repetitive data.

In terms of space consumption Skew7 uses large amounts of secondary memory in your TMP directory, Radixsort uses large amounts of main memory.

#### Which alphabets are allowed?

GenMap can only handle nucleotide sequences (A, C, G, T, N). If you load files including other letters (such as IUPAC notation for amibuous bases, GenMap will print a warning and convert all other characters to N.