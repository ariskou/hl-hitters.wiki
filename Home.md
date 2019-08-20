== HL-Hitters ==

This project contains the C++ source code produced and used in the course of performing the research that resulted in the following publication:

//An exact and O(1) time heaviest and lightest hitters algorithm for sliding-window data streams//

[[http://utopia.duth.gr/~akoutsia|Remous-Aris Koutsiamanis]], [[http://utopia.duth.gr/~pefraimi/|Pavlos S. Efraimidis]]

The 5th FTRA International Conference on Multimedia and Ubiquitous Engineering (MUE 2011),
Loutraki, Greece, June 28-30, 2011. (**accepted**)

//Abstract// - In this work we focus on the problem of ﬁnding the heaviest-k and lightest-k hitters in a sliding window data stream. The most recent research endeavours have yielded an e-approximate algorithm with update operations in constant time with high probability and O(1/e) query time for the heaviest hitters case.

We propose a novel algorithm which for the ﬁrst time, to our knowledge, provides exact, not approximate, results while at the same time achieves O(1) time with high probability complexity on both update and query operations. Furthermore, our algorithm is able to provide both the heaviest-k and the lightest-k hitters at the same time without any overhead. 

In this work, we describe the algorithm and the accompanying data structure that supports it and perform quantitative experiments with synthetic data to verify our theoretical predictions.

A draft version of the accepted paper is available on [[http://arxiv.org/abs/1103.0116|arXiv]].

Detailed [[Installation|building and running instructions]] are also provided. 