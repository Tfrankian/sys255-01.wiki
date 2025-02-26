DHCP Relay Agent (DHCP Option 82)
Packet Analysis: Look for Relay Agent Information (Option 82) in the DHCP Discover/Request packets.
Purpose: Used to forward DHCP requests across different subnets.

DHCP NAK (Negative Acknowledgment)
Packet Analysis: A DHCP NAK packet is sent when a client requests an invalid or expired IP address.
Purpose: Informs the client that the requested lease is not valid, forcing it to restart the DHCP process.

DHCP Rebinding (T1 & T2 Timers)
Packet Analysis: Look for a DHCP Request at 50% (T1) and 87.5% (T2) of lease time before expiration.
Purpose: Ensures the client can renew or rebind its lease before losing connectivity