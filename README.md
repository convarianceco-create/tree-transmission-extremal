# The Path Maximises the Difference Between Extreme Transmission Sums in Trees

For a tree $T$ on $n$ vertices, the transmission of a vertex is the sum of its distances to all vertices. Let $D_k(T)$ be the sum of the $k$ largest transmissions minus the sum of the $k$ smallest. The manuscript proves that $D_k(T)\le D_k(P_n)$ for every $1\le k\le \lfloor n/2\rfloor$. It also gives a closed formula for the extremal value.

This proves Conjecture 7.2 of Shunya Tamura, José Luis Palacios, and Aleksandar Petojević. Their Theorem 6.2, Lemma 7.1, and Proposition 7.1 give two consequences: among trees of a fixed order, the path uniquely maximises both the hitting-time asymmetry index and the hitting-time index. [Original paper, arXiv:2612.03860v1](https://arxiv.org/abs/2612.03860v1)

The [v1.0.0 release](https://github.com/convarianceco-create/tree-transmission-extremal/releases/tag/v1.0.0) contains the English manuscript and its LaTeX source. The proof uses centroid-rooted edge cuts, a path-merging inequality, and estimates at two transmission thresholds. It applies to all tree orders without relying on a finite search.

OpenAI Codex contributed to proof development, mathematical review, and preparation of the manuscript.
