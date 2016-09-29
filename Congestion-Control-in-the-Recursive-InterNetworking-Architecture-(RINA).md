## Authors
* Peyman Teymoori<sup>1</sup>, University of Oslo,
* Michael Welzl, University of Oslo,
* Stein Gjessing, University of Oslo,
* Eduard Grasa, i2CAT,
* Roberto Riggio, CREATE-NET,
* Kewin Rausch, CREATE-NET,
* Domenico Siracusa, CREATE-NET.

<sup>1</sup> Primary contact: peymant [AT] ifi.uio.no

## Resources
* [Link to the paper](https://heim.ifi.uio.no/michawe/research/publications/icc16-rina.pdf)
* link to the RINASim snapshot used in article

## Scenario description

* The goal of this demonstration is to show how RINA’s Aggregate Congestion Control (ACC) policies are used in a dumbbell network topology. In particular, we show how flows can be aggregated and controlled using one congestion controller to reduce the negative effect of competing flows for a shared bandwidth on each other.
* The simulation scenario is in the _AggregateCongestionControl_ folder in /examples.
* This scenario generates a number of measures. To name a few, congestion window size, CWND, and the output queue length at the bottleneck link. The other metrics such as end-to-end delay and transmission completion can be calculated using the round-trip time and received ACK measures, respectively.

## Simulation setup
* explanation of omnetpp.ini content
* explanation of config.xml content

## Results
* how to run the scenario in order to reproduce same results as in the paper
* result analysis including how to interpret them
* fingerprint check