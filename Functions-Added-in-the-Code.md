**1. Calculate PTO :**

 * Calculates the value of PTO .

 * Parameters : RTT (Round Trip Time), Flightsize (Outstanding bytes), Current PTO (Probe Time Out value),

   RTO (Retransmission Time Out).
  
   **file path:**  src/internet/model/tcp-tlp.cc
 
**2. PTO Timeout :**
 
 * Triggered when PTO event fires.
                    
 * Sends a probe packet to avoid waiting for RTO to initiate fast recovery. 

   **file path :**  src/internet/model/tcp-socket-base.cc 

**3.** Created a event named m_tlptimerEvent

   **file path :**  src/internet/model/tcp-socket-base.cc  