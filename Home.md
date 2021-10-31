# Welcome to the ns3-tcp-dcr wiki!

## TCP - Delayed Congestion Response (TCP-DCR)

The popularity of wireless networking has increased dramatically over the past few years. However, integrating high delay, high channel error wireless networks
with existing wired networks still poses significant challenges to the research community. Incorporating end-to-end
congestion control for wireless networks is one of the
primary concerns. Considering that TCP is the most
prevalent congestion control protocol used on the wired
Internet, compatibility issues would necessitate its use on
wireless networks as well. But, TCP was designed to work
well in networks with low channel error rates and when
used in wireless networks which are generally characterized by larger channel error rates, the losses due to channel
errors also get treated as congestion losses, resulting in
suboptimal performance.

When both congestion losses and losses due to the
transmission errors can occur, a simple solution would be
to let the link-layer mechanisms recover the losses due to
transmission errors and the transport protocol to recover the
losses due to congestion. In order to maintain the segregation between the different layers of the TCP/IP stack, the
link layer should not be required to know the semantics of
the transport level protocol and the transport layer should
not expect explicit notification about the type of the loss from
the network layer. Based on these ideas and the additional
requirement that the solution should be simple and
incrementally deployable, in this assignment, we modify the existing tcp protocol in the ns3 source code to delay the congestion response.

TCP-DCR works in conjunction with a simple link-level
protocol to provide the benefits of standard TCP implementations without the associated degradation in performance due to channel errors in wireless networks. In TCPDCR, the response to the receipt of duplicate acknowledgements (henceforth referred as dupacks) is delayed by a
short bounded period . If the packet is recovered by link level retransmission before the end of the delay period 
(indicated by the receipt of a cumulative acknowledgement
acknowledging the lost packet), TCP-DCR proceeds as if the
packet loss never occurred. However, if the packet is not
recovered by link-level retransmission by the end of the
delay period, TCP-DCR protocol triggers the congestion
recovery algorithms of fast retransmission and recovery. By
doing this, we effectively change the paradigm of TCP that
all losses are due to congestion to the paradigm that all losses
are due to channel errors for a period of Round Trip Time. It may be noted here
that no changes need to be made for the TCP at the receiver
and base stations are not required to maintain any TCP related state information.

## Modifications in TCP  
1) Note the time of arrival of dupack.
2) Find the value of RTT and trigger the congestion control algorithm only when the packet is not retrieved by the receiver in the delayed time i.e. RTT ( Round Trip Time ).
3) If the packet failure is due to channel errors, then recover the packet using link layer retransmission.
4) If the packet is not recovered in the delayed time, then trigger congestion control algorithm. 


## Use the following steps to build ns-3

1) Configure and build the repository using the following commands:
- Configure ns3
 - ./waf configure -d --enable-examples --enable-test
- Build ns3
 - ./waf
 
## References
1) TCP DCR paper IEEE   https://ieeexplore.ieee.org/document/1492363/ 
2) https://www.nsnam.org/
3) https://www.nsnam.org/docs/models/html/tcp.html
