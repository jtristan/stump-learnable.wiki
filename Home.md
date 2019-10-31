# Motivation

### Safe machine learning

### Education

### Mechanized mathematics

# Authors
* [Jean-Baptiste Tristan](https://jtristan.github.io/) (Lead)
* [Koundinya Vajjha](https://kodyvajjha.github.io/)
* [Joseph Tassarotti](http://cs.bc.edu/~tassarot/)

# Publications

# The proof

The proof is split between two directories. In directory [lib](https://github.com/jtristan/stump-learnable/tree/master/src/lib) you will find generic lemmas about probability theory, vectors, etc. In directory [stump](https://github.com/jtristan/stump-learnable/tree/master/src/stump) you will find the definition of the machine learning algorithm to lean decision stumps and the proof that it is probably approximately correct. 

The development starts with the [definition](https://github.com/jtristan/stump-learnable/blob/master/src/stump/setup_definition.lean) of the problem of learning decision stumps and is accompanied by basic [measurability](https://github.com/jtristan/stump-learnable/blob/master/src/stump/setup_measurable.lean) results and some simple [properties](https://github.com/jtristan/stump-learnable/blob/master/src/stump/setup_properties.lean).

The [definition](https://github.com/jtristan/stump-learnable/blob/master/src/stump/algorithm_definition.lean) of the algorithm is also accompanied by both [measurability](https://github.com/jtristan/stump-learnable/blob/master/src/stump/algorithm_measurable.lean) results about the learning algorithm and its [properties](https://github.com/jtristan/stump-learnable/blob/master/src/stump/algorithm_properties.lean).

The proof also makes use of basic results on the [sample complexity](https://github.com/jtristan/stump-learnable/blob/master/src/stump/sample_complexity.lean) function associated with learning decision stumps and a technical result of analysis proving the [existence](https://github.com/jtristan/stump-learnable/blob/master/src/stump/to_epsilon.lean) of a specific point on the real line.

The final proof is decomposed into two files. The first one contains all the [critical lemmas](https://github.com/jtristan/stump-learnable/blob/master/src/stump/stump_pac_lemmas.lean) that one finds in textbook proofs. The second one contains the [final](https://github.com/jtristan/stump-learnable/blob/master/src/stump/stump_pac_theorem.lean) proof and glues everything together. 