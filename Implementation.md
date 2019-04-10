# Conditions added in SocketBase
**1. SendPendingData :** This  function is called before sending any data packet. 
* Here we check for PTO scheduling conditions after sending each data packet. If the conditions  are satisfied, we further check if PTO timer is running.
* Any running PTO timers is cancelled.
* PTO timer is rescheduled using the new PTO value.


**2. ReceivedAck :** This  function is called after receiving an acknowledgement for sent data.
* Here we first calculate the updated value of the PTO timer using CalculatePTO function.
* Check if the packet sent was already a probe or not.
* If the last sent packet was not a probe packet, then we reschedule the PTO timer using the newly calculated value of the PTO.

**3.** Whenever a timer expires, PTOtimeout event is triggered. This calls the PTOtimeout function. This is where further conditions are checked and the probe is sent.