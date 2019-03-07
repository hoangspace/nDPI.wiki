# Network Monitoring by using nDPI library

![](https://raw.githubusercontent.com/hoangspace/nDPI/intern/ndpi/Intern%20Network%20Monitoring.png)

Client environment: `Windows`

## Week 1
  Overview the project
* C/C++
* git
* tcp/ip
* network protocol
* network analytic

## Week 2
 Understand `ndpi` features by `ndpi example` (ndpi example is located at https://github.com/hoangspace/nDPI/tree/intern/ndpi)
* supported protocols
* terms: packet, throughput, flow, server, client
* `TBD`

## Week 3
  Start project with name `netmon` that has existed functions of `ndpi example`, exercise to change some function of `ndpi example`

  `TBD`
## Week 4, Week 5
  Coding and complete `netmon`, target protocols: HTTP, HTTPS, FTP, Google, Facebook, DNS, Web8080, RDP, and `some custom protocols`

   Raw data export to one file for each duration ( default duration is 30 seconds, this value can be modified):
      `flow_id, dttm_fist, dttm_last, machine_name, protocol_name, packets_count, bytes_send, bytes_receive, source_ip, dest_ip packet_size_64, packet_size_128, packet_size_256, packet_size_512, packet_size_1024, packet_size_1024p`
* `flow_id`: id of the flow
* `dttm_fist`: date time when it get first packet
* `dttm_last`: date time when it get last packet
* `machine_name`: machine name or hostname of reported client
* `protocol_name`: name of protocol, example: `HTTP`, `FTP`, `Google`, ...
* `packets_count`: total packets in monitoring duration
* `bytes_send`: total bytes sent in monitoring duration
* `bytes_receive`: total bytes received in monitoring duration
* `source_ip`: ip address of source in flow
* `dest_ip`: ip address of destination in flow
* `packet_size_64`: total packets have size <= 64 bytes
* `packet_size_128`: total packets have 64 < size <= 128 bytes
* `packet_size_256`: total packets have 128 < size <= 256 bytes
* `packet_size_512`: total packets have 256 < size <= 512 bytes
* `packet_size_1024`: total packets have 512 < size <= 1024 bytes
* `packet_size_1024p`: total packets have size > 1024 bytes
# Week 6
  Build system ELK

  `TBD`
# Week 7
  Integrate all modules, test and fix bugs

  `TBD`
# Week 8
  Report, evaluation, complete the project

  `TBD`
