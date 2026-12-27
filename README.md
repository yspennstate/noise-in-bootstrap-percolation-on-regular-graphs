# Noise in bootstrap percolation on regular graphs

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.25565582](https://doi.org/10.5281/zenodo.25565582) (all versions).

Yitzchak Shmalo

In k-neighbour bootstrap percolation on a finite graph every vertex is a seed with probability p, and a vertex with at least k infected neighbours becomes infected. The paper asks how the event that everything is finally infected reacts, at the critical density, when a small fraction of the seeds is resampled. It answers two questions of Zs. Bartha and G. Pete ([Noise sensitivity in bootstrap percolation](https://arxiv.org/abs/1509.08454), Questions 1.3 and 1.4).

- On random d-regular graphs with 2 ≤ k ≤ d-2 the event is noise stable for almost every graph. The correlation between the outcomes before and after resampling converges in probability to a function of d, k and the resampled fraction.
- For the same d and k there are connected d-regular expanders whose critical density stays away from 0 and 1 and on which the event is noise sensitive. For d ≤ 2k, for example d = 4 and k = 2, they contradict the conjecture in Remark 2.5 of the paper of Bartha and Pete. For d ≥ 2k+1 every number strictly between 0 and 1 is the limit of the critical densities of such a sequence.
- There are vertex-transitive graphs whose critical density tends to 0 and on which the event is noise stable.

The rate at which the correlation tends to 1, and vertex-transitive expanders, are among the open problems in Section 11.

The paper is `paper/main.pdf`, with source `paper/main.tex`.
