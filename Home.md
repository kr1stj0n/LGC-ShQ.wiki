Welcome to the LGC-ShQ wiki!

Logistic Growth Congestion Control using a Shadow Queue (LGC-ShQ) is a new
ECN-based congestion control mechanism for datacenters. LGC-ShQ relies on ECN
feedback from a Shadow Queue, and it uses ECN not only to decrease the rate, but
it also increases the rate in relation to this signal. Real-life tests in a
Linux testbed show that LGC-ShQ keeps the real queue at low levels while
achieving good link utilization and fairness.

Datasets of the conducted experiments as well as all the necessary tools and
scripts needed to replicate the key results (Figures 4-7) described in the paper
are located <a
href="https://github.com/kr1stj0n/LGC-ShQ/tree/main/scripts-tools-dataset">here</a>,
where there is a directory for each Figure.

One can start a certain experiment by running the `main.sh` bash script from the
terminal. To set the parameters of the experiment, check the `param.sh` script.
`setup.sh` script is used to setup the testbed, configure the queue at the
router and congestion control at the end hosts. `run.sh` script contains the
commands to run the applications and the TCP and queue loggers, which are
located in the <a
href="https://github.com/kr1stj0n/LGC-ShQ/tree/main/scripts-tools-dataset/scripts">scripts</a>
directory. Collecting, parsing and plotting the statistics is performed by
`stats.sh` together with the matplotlib scripts.