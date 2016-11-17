## Authors
* primary contact Author1, institution,
* Author2, institution
* Author3, institution

## Resources
* link to the paper
* link to the RINASim snapshot used in article

## Scenario description
In this tutorial, we show how to configure and use topological routing and forwarding policies for datacenter. In special, we show how to work with the Groups Rules and Exceptions forwarding policies (GRE family) and both distributed and centralized routing.

The scenario used in this tutorial can be found under the folder “/examples/Tutorials/Topological_DC_Routing”, and is composed by the following files:

*	net.ned: Network description.

*	omnet.ini: Network and overall configuration.

*	shimqoscube.xml: QoSCubes definition for shim-DIFs.

*	qoscube.xml: QoSCubes definition for upper DIFs.

*	shimconnectionset[Central].xml: Definition of preconfigured flows.

*	qosreq.xml: QoS requirements of preconfigured flows.

*	directory.xml: Configuration of IPCP locations

The network described in “net.ned” is a modified clos DC network with 8 pods with 6 ToRs each and 4 spine-sets of 3 spines each as seen in figure X. In addition, for the centralized routing configuration, manager servers have been connected to the two first ToRs of each pod. 

The main objective of this scenario is to show how routing and forwarding policies behave after some flow failures. In order to do that, multiple flows are “killed” after the network is stable and, after it has been stabilized again, all ToRs try to communicate between them.

In this scenario we consider 4 different configurations:

*	Default configuration

Errorless configuration with a default link state routing and forwarding tables.

*	GRE Static configuration “routingxceptions”

Errorless configuration with GRE policies without routing

*	GRE Distributed configuration “routingxceptionsErrors”

Scenario with multiple random errors, GRE policies and distributed erro-based routing.

*	GRE Centraliced configuration “centralized”

Scenario with multiple random errors, GRE policies and centralized erro-based routing.


## Simulation setup
* explanation of omnetpp.ini content
* explanation of config.xml content

## Results
* how to run the scenario in order to reproduce same results as in the paper
* result analysis including how to interpret them
* fingerprint check