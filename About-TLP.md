## Tail Loss Probe - fast recovery on tail losses

   Tail Loss Probe (TLP) leverages RACK to further reduce RTO recoveries. TLP triggers fast recovery to quickly
repair tail losses that can otherwise be recovered by RTOs only. After an original data transmission, TLP sends a probe data segment within one to two RTTs. The probe data segment can either be new, previously unsent data, or a retransmission of previously sent data just below SND.NXT. In either case the goal is to elicit more feedback from the receiver, in the form of an ACK (potentially with SACK blocks), to allow RACK to trigger fast recovery instead of an RTO.

### Phases of TLP :
**Phase 1:** Scheduling a loss probe

  **Step 1:** Checking conditions for scheduling a PTO.

       A sender should check to see if it should schedule a PTO in the
       following situations:

          1.  After transmitting new data that was not itself a TLP probe .

          2.  Upon receiving an ACK that cumulatively acknowledges data .

          3.  Upon receiving a SACK that selectively acknowledges data that was
              last sent before the segment with SEG.SEQ=SND.UNA was last
              (re)transmitted .

        A sender should schedule a PTO only if all of the following
        conditions are met:

          1.  The connection supports SACK .

          2.  The connection has no SACKed sequences in the SACK scoreboard .

          3.  The connection is not in loss recovery .
  

   **Step 2:** Select the duration of the PTO.

       A sender SHOULD use the following logic to select the duration of a
       PTO:

            TLP_timeout():

            If SRTT is available:
               PTO = 2 * SRTT

               If FlightSize = 1:
                  PTO += WCDelAckT

               Else:
                  PTO += 2ms

            Else:
               PTO = 1 sec

            If Now() + PTO > TCP_RTO_expire():
               PTO = TCP_RTO_expire() - Now()

   Aiming for a PTO value of 2*SRTT allows a sender to wait long enough
   to know that an ACK is overdue.



**Phase 2:** Sending a loss probe

1. Probe packet can be a new data packet or a already sent packet (last transmitted packet.) 

2. Last transmitted because of the SACK blocks we get to know the previously missing packets in the window .

   When the PTO fires, transmit a probe data segment:

         TLP_send_probe():
             If an unsent segment exists AND the receive window allows new data to be sent:
                   Transmit the lowest-sequence unsent segment of up to SMSS
                   Increment FlightSize by the size of the newly-sent segment

             Else:
                   Retransmit the highest-sequence segment sent so far
       
             The cwnd remains unchanged



**Phase 3:** ACK processing

1.  On each incoming ACK, the sender should cancel any existing loss probe timer.  
   
2.  The sender should then reschedule the loss probe timer if the conditions in Step 1 of Phase 1 allow.


**Tail Loss Probe: An Example**

   Following is an example of TLP.  All events listed are at a TCP
   sender.

  **1.** Sender transmits segments 1-10: 1, 2, 3, ..., 8, 9, 10.  There is
       no more new data to transmit.  A PTO is scheduled to fire in 2
       RTTs, after the transmission of the 10th segment.

  **2.** Sender receives acknowledgements (ACKs) for segments 1-5;
       segments 6-10 are lost and no ACKs are received.  The sender
       reschedules its PTO timer relative to the last received ACK,
       which is the ACK for segment 5 in this case.  The sender sets the
       PTO interval using the calculation described in step (2) of the
       algorithm.

  **3.** When PTO fires, sender retransmits segment 10.

  **4.** After an RTT, a SACK for packet 10 arrives.  The ACK also carries
       SACK holes for segments 6, 7, 8 and 9.  This triggers RACK-based
       loss recovery.

  **5.** The connection enters fast recovery and retransmits the remaining
       lost segments.