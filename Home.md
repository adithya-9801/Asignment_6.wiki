## 1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.

a. What is the 48-bit Ethernet address of your computer?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/d458348f-e192-4bbc-ae29-f0d84b70dec8)




b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/7761ce2c-e843-45d0-9deb-95a90c997af9)


_The 48 bit destination address in the Ethernet frame is 00:06:25:da:af:73 which is also the address of the router/gateway._

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/a34e8564-d160-49b8-b943-fac8521159ad)


_No this is the address of the router/gateway to which the source computer is sending the request.From there it gets transferred to the destination computer._

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/b61f9a47-57bb-4930-9b1d-efdc63c8e890)

_The upper layer corresponds to the network layer as per the type field._


2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.

a. What is the value of the Ethernet source address?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/b61ee19f-7edc-4325-af2b-3d2aaf4e7c03)


b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/7fe6c0e6-5b6c-449c-a0b8-852b2650148e)

Yes it is the ethernet address of our computer.


c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/49a811ca-103e-4a5c-aed8-1080e8f4fb4e)


3. Answer the following questions based on the contents of the ARP Request packets.

a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/737d0f4e-1411-4d05-bce1-d260a9435ecb)


b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/4316a2d7-148c-4a19-a57d-1f9c81b8347c)


c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/575c5adf-aa9b-4429-8ba1-45276f5ecaf9)

The ARP opcode field begins 20 bytes from the very beginning of the Ethernet frame. On clicking the OPCODE field, we see the hex values 20-21.


d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?


![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/87dd384a-0830-4956-bf9f-f7760e4dbf85)


e. Does the ARP message contain the IP address of the sender?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/2fb84474-49f9-469b-9f18-fa8d59215315)


f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/53d16213-216f-4dc0-81ba-f42e7b5c7068)


4. Answer the following questions based on the contents of the ARP Reply packets.

a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?


![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/13fbf848-1011-4878-8d7f-9eed40512d39)


_It begins at 20-21 st field._


b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/b3849226-98f1-4b08-bfc2-c5f45efa8f5a)

The value of the OPCODE field within the arp payload in response packet is 2

c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/815b837a-d86d-4f67-998e-29a3dbbd6b31)

Yes because we can confirm that this packet contains the answer since it contains sender's IP field.


d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/4fd7bc5b-1537-4712-8a16-b60b36714a71)

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/d2666be6-a38b-4764-b960-e43ba1172e62)


e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

There is no response for the second ARP request packet because ARP request packet is a broadcast message and the arp response is unicast . So the system which has the ip that is queried by the server will send a unicast response packet back to the router. So since the traffic is captured from this system which has the ip .105,we are not able to see the reply arp packet which is sent back.

![image](https://github.com/adithya-9801/Asignment_6/assets/103358857/63d245d7-e77d-4d34-9c88-a2b816115d7e)

since our ip is .105 and the sender ip is .104 and .104 gets its reply only from .117 .











