# Working with Protocols in jnetpcap-api

jnetpcap-api provides robust support for working with a wide range of network protocols. This section covers the basics of protocol handling, packet dissection, and protocol-specific operations.

## Supported Protocols

jnetpcap-api supports numerous protocols across different network layers, including but not limited to:

- Link Layer: Ethernet, PPP, SLIP
- Network Layer: IPv4, IPv6, ICMP, ICMPv6
- Transport Layer: TCP, UDP, SCTP
- Application Layer: HTTP, FTP, SMTP, DNS

## Packet Dissection

To work with protocols, you'll typically follow these steps:

1. Capture or load a packet
2. Create protocol-specific header objects (can be reused for multiple packets)
3. Use the header objects to extract protocol-specific information

Here's a basic example using IPv4:

```java
NetPcap pcap = NetPcap.openOffline("your_capture_file.pcap");
Packet packet = new Packet();
Ip4 ip4 = new Ip4();

while (pcap.nextEx(packet)) {
    if (packet.hasHeader(ip4)) {
        System.out.println("Source IP: " + FormatUtils.ip(ip4.source()));
        System.out.println("Destination IP: " + FormatUtils.ip(ip4.destination()));
    }
}
```

## Protocol-Specific Operations

jnetpcap-api provides classes for each supported protocol, allowing you to perform protocol-specific operations. For example, with TCP:

```java
Tcp tcp = new Tcp();
while (pcap.nextEx(packet)) {
    if (packet.hasHeader(tcp)) {
        System.out.println("Source Port: " + tcp.source());
        System.out.println("Destination Port: " + tcp.destination());
        System.out.println("Sequence Number: " + tcp.seq());
        System.out.println("ACK Number: " + tcp.ack());
    }
}
```

## Protocol Analysis

For more advanced protocol analysis, jnetpcap-api offers:

1. **Protocol Stacks**: Analyze entire protocol stacks within a packet.
2. **Custom Protocol Handlers**: Develop handlers for proprietary or unsupported protocols.
3. **Protocol Statistics**: Gather statistics on protocol usage within a capture.

## Best Practices

1. Always check if a packet contains the header you're looking for using `packet.hasHeader()`.
2. Use appropriate protocol classes for different layers to ensure accurate parsing.
3. Consider performance implications when working with large packet captures.
4. Use a while loop with `nextEx()` to process all packets in a capture file or live capture.
5. Create protocol header objects outside the packet processing loop and reuse them for efficiency.

For more detailed information on specific protocols, refer to the individual protocol sections in this wiki.