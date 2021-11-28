# Welcome to the ns3-tcp-dcr wiki!

## TCP - Delayed Congestion Response (TCP-DCR)

Nowadays, usage of wireless networks has dramatically increased. However, integrating high delay, high channel errors in wireless networks with existing wired networks still poses significant challenges to the research community. Implementing end to end congestion control in wireless networks is one of the major challenges.  TCP is the most prevalent congestion control protocol used on the wired Internet. There are many compatibility issues between TCP in wired and wireless networks . But, TCP was designed to work well in networks with low channel error rates and when used in wireless networks which are generally characterized by larger channel error rates, the losses due to channel errors also get treated as congestion losses, resulting in suboptimal performance.

While both congestion losses and losses due to the transmission errors can occur. A solution to segregate the above two losses could be to allow the link-layer mechanisms to recuperate the losses due to transmission errors and the transport protocol to recover the losses due to congestion. To preserve the segregation among the exclusive layers of the TCP/IP stack, the link layer need not be required to realise the semantics of the transport level protocol and the transport layer must now not assume specific notification about the kind of the loss from the network layer. Primarily based on these thoughts and the additional requirement that the answer ought to be simple and incrementally deployable, in this assignment, we worked and modified the prevailing tcp protocol in the ns3 source code to detain the congestion response.

TCP-DCR works along with a simple link-level protocol to offer the advantages of standard TCP implementations without the associated degradation in performance in wireless networks which occur due to channel errors. In TCP-DCR, the reaction to the receipt of duplicate acknowledgements (henceforth referred as dupacks) is behind schedule through a brief bounded duration . If the packet is recovered by link-layer stage retransmission before the end of the delay period (indicated by means of the receipt of a cumulative acknowledgement acknowledging the loss packet). It proceeds further as if packet loss never happened. But if the packet isn't always recovered via link-level retransmission within delay duration, TCP-DCR protocol triggers the congestion restoration algorithms of fast retransmission and recovery processes. TCP DCR attempts to solve this issue. It increases the time at which fast retransmit/recovery algorithms are triggered by a time interval 𝜏. This gives a chance to the link layer to recover the lost packet if it is due to channel errors. If not it triggers the congestion algorithms. Because of increasing the time for triggering the congestion control algorithms, we are tring to differentiate between packet loss due to channel errors and packet loss due to congestion. So layer 4 and layer 3 of the tcp/ip stack are totally independent of one another. One of the main advantages of doing this is that we are not reducing the congestion window size for packet loss due to channel errors. Thereby increasing throughput and utilizing the bandwidth to the maximum extent. It may be mentioned right here that no adjustments need to be made for the TCP at the receiver and base stations are not required to hold any TCP related state data.


## Modifications in TCP  
1) Note the time of arrival of dupack.
2) Find the value of RTT and trigger the congestion control algorithm only when the packet is not retrieved by the receiver in the delayed time i.e. RTT ( Round Trip Time ).
3) If the packet failure is due to channel errors, then recover the packet using link layer retransmission.
4) If the packet is not recovered in the delayed time, then trigger congestion control algorithm. 

## Steps for Implementation
1) After understanding the concepts of TCP-DCR, refer the source code of ns3.
2) tcp-option.h and tcp-option.cc files need changes, since we are adding additional feature to ns-3. To make comparison of TCP without DCR and TCP with DCR, adding dcr option is necessary.
3) Refer tcp-socket.cc and tcp-socket.h files and understand all the modules and variables.
4) Our main motto here is to delay the response of the sender to duplicate acknowledgements, so modify dupak() module in the tcp-socket-base.cc file. 
5) Write a test script to make sure that the tcp-dcr feature is working fine.


## Study Material
1) Understanding the concepts of Congestion control in TCP is vital for implementing Delayed Congestion Response. Click [here](https://www.geeksforgeeks.org/tcp-congestion-control/)
2) To learn about TCP-Delayed Congestion Response. Click [here](https://cesg.tamu.edu/wp-content/uploads/2012/04/reddy_papers/dcr_net04.pdf)
3) To learn about TCP models. Click [here](https://www.nsnam.org/docs/models/html/tcp.html)
4) Understand all the modules in tcp-socket-base.h.
5) To learn how to write test scripts, refer example scripts [ examples/tutorial/fifth.cc, examples/tutorial/third.cc, examples/wifi/wifi-tcp.cc ]


## Formula for Delayed Response Time

  mdcrRetxThresh = mRetxThresh +  ((Window () * (m_rtt->GetEstimate ().GetMilliSeconds () * 1.0 / m_instRtt.GetMilliSeconds ()))/m_tcb->m_segmentSize) </br>
  
  - Window () - Limit the size of in-flight data by cwnd </br>
  - m_rtt - Round Trip Time </br>
  - m_instRtt - Instantaneous Round Trip Time </br>
  - m_tcb->segmentSize - segment size </br>

  REFERENCE : TCP DCR paper IEEE   https://ieeexplore.ieee.org/document/1492363/ 


## Important points about DupAck () module in tcp-socket-base.cc
1) There are 6 different congestion states in ns-3. They are:
    -  CA_OPEN
    -  CA_DISORDER
    -  CA_RECOVERY
    -  CA_CWR
    -  CA_LOSS
    -  CA_LAST_STATE
    <br>For more information about the congestion states, click [here](https://www.nsnam.org/doxygen/classns3_1_1_tcp_socket_state.html#a6fc313945a33d48fd60cbffe0c787b19).
2) Different measures are taken after receiving dupack at any of the above congestion states.
3) The only states that we are concerned with for adding dcr feature in the tcp is in CA_OPEN and CA_DISORDER.
4) In the case of CA_OPEN, we initialize the re-transmission threshold time ( The time after which the re-transmission is started ). But in the case of CA_DISORDER, we check whether the dupacks count has reached the threshold, if so we trigger the re-transmission.


## Use the following steps to build ns-3

1) Configure and build the repository using the following commands:
 ./waf configure -d --enable-examples --enable-test
 ./waf
2) Running test script to check the performance of TCP-DCR
-  ./waf --run="scratch/tcp-dcr-script.cc <options>=value"
 <br>available options:
   - nWifi = Number of wifi STA devices
   - tracing = Enable pcap tracing
   - DCR = Enable DCR
   - edt = EnergyDetectionThresholdThreshold energy of a received signal
   EXAMPLE:
    - ./waf --run="scratch/tcp-dcr-script.cc --dcr=false --edt=40.0 "
    - ./waf --run="scratch/tcp-dcr-script.cc --dcr=true --edt=40.0 "
 
## References
1) TCP DCR paper IEEE   https://ieeexplore.ieee.org/document/1492363/ 
2) https://www.nsnam.org/
3) https://www.nsnam.org/docs/models/html/tcp.html
