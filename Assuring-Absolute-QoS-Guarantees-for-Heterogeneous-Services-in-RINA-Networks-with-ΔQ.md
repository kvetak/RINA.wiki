## Authors
* primary contact Author1, institution,
* Author2, institution
* Author3, institution

## Resources
* link to the paper
* link to the RINASim snapshot used in article

## Scenario description
In this tutorial, we show how to configure and use basic ΔQ scheduling policies to provide differentiable treatment to services given their QoS. In addition, a first approach to the interaction between ΔQ policies and congestion control is shown, allowing for a reasonable overbooking of resources while maintaining QoS requirements (with the dynamic data-rate reduction of flows given based on their requirements).

The scenario used in this tutorial can be found under the folder “/examples/Tutorials/DeltaQ_Scheduling”, and is composed by the following files:

*	net.ned: Network description.

*	omnet.ini: Network and overall configuration.

*	QTA.xml: Configuration of the QTAMux used for ΔQ policies.

*	shimqoscube.xml: QoSCubes definition for shim-DIFs.

*	{cong/free}_qoscube.xml: QoSCubes definition for upper DIFs in congestion controlled and free scenarios.

*	connection{shim/set3/set9}.xml: Definition of preconfigured flows.

*	qosreq.xml: QoS requirements of preconfigured flows.

*	data{0/1x3/1x9/10x3}.xml: Data flows definition for the different configurations.

*	directory.xml: Configuration of IPCP locations

The network described in “net.ned” is a 6 nodes network describing containing the sub-set of datacenter nodes as seen in figure X. In this network, the main flows to consider are those departing from node A towards nodes B and C, being those full ToR-2-ToR flows. In addition, emulating the bandwidth usage of other flows that could collide with those, multiple flows between nodes in that path are allocated.

While in all scenarios, the ΔQ policies inform of congestion in the form of ECN marking, QoSs in the Free* scenarios are configured to ignore them, resulting in high losses for low cherished flows under periods of high load. For the Cong* scenarios, instead, QoSs are configured to reduce the data-rate of the aggregated flows according to the arrival of ECN marked PDUs, resulting in low losses, even in periods of high load of flows with high priority.
In terms of flows and QoS. In this scenario we considered a 3x3 Cherish/Urgency matrix. For each position, we define the QoS identifier as A*, B* and C* from more urgent to less, and *1, *2 and *3 from more cherished to less. Given the urgency of flows, we considered 3 different of aplications:

*	QoSs A*: Realtime voice traffic. ON/OFF traffic with small PDUs and without retransmission.

*	QoSs B*: Video on demand and web browsing. ON/OFF traffic with MTU sized PDUs and retransmission of losses.

*	QoSs C*: Filetransfer. Constant traffic with MTU sized PDUs and retransmission of losses.

With those QoSs, we considered 3 configurations for each, considering flows of 1 or 10 Mbps and using the full Cherish Urgency matrix or only the triad A2, B1 and C3. In total, for this tutorial we consider 6 different configurations for the scenario:

*	Without congestion control:

 *	Free1Mbps3QoS

 *	Free1Mbps9QoS

 *	Free10Mbps3QoS

*	With congestion control:

 * 	Cong1Mbps3QoS

 * 	Cong1Mbps9QoS

 * 	Cong10Mbps3QoS


## Simulation setup
* explanation of omnetpp.ini content
* explanation of config.xml content

## Results
* how to run the scenario in order to reproduce same results as in the paper
* result analysis including how to interpret them
* fingerprint check