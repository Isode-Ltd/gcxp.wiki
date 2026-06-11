The Guard Content Exchange Protocol (GCXP) is an application-level protocol used for exchange content between two systems through a guard device or possibly a series of guard devices. 

For instance, two messaging services may exchange content through a series of guard devices. A GCXP end-to-end session is typically used to provide for a unidirectional flow of traffic between a producing service (the producer) and a consuming service (the consumer). The producer is a peer to the first guard in this series. The consumer is a peer to the last guard in the series. Each guard has two peers, one which it receives content from, the inbound peer, and one which it forwards traffic to, the outbound peer.

Where two messaging system need to transfer bidirectionally, two separate GCXP end-to-end sessions must be configured and used, each with independent series of guard devices. For instance, to support instant messaging dialog between a user of one system and a user of another, two separate and independent GCXP streams are required.

Depending on the application protocol and operational requirements, GCXP can be configured allow signalling of successful/non-successful transfer of application data to be given to the provider, as may be needed for reliable delivery. However, this is optional as other cases, such signaling is probihited. GCXP is designed to allow guard devices to integrate with physical-layer data diodes.

GCXP can be used to exchange application data in any form.