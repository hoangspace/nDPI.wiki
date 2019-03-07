# Network Monitoring by using nDPI library

![](https://raw.githubusercontent.com/hoangspace/nDPI/intern/ndpi/Intern%20Network%20Monitoring.png)

Client environment: `Windows`

## Week 1, Week 2
  Overview the project
  
  Knowledge requirement:
* C/C++
* git
* tcp/ip
* network protocol
* network analytic
* programming with `pcap` library

 Understand `ndpi` features by `ndpi example` (`ndpi example` is located at https://github.com/hoangspace/nDPI/tree/intern/ndpi)
* supported protocols
* terms: packet, throughput, flow, server, client
* add, remove protocols from library
* use protos file to add sub protocol
* understand `HTTP`, `HTTPS`, `DNS` protocol, how `ndpi` library identify a packet is belong to `HTTP`, `HTTPS`, `DNS`

 **Exercise**: change `ndpi example` to:
* monitor all devices if command line don't have `-i` option
* new param `-a` to get ip addresses of interfaces for monitoring
* define your custom protocols (3 - 5 protocols)

## Week 3
  Start project with name `netmon` that has existed functions of `ndpi example`, but `netmon` only accept these parameters: `-i`, `-a`, `-m`, `-p`

## Week 4, Week 5, Week 6
  Coding and complete `netmon`, target protocols: HTTP, HTTPS, FTP, Google, Facebook, DNS, Web8080, RDP, and `some custom protocols`

   Raw data export to one file for each duration ( default duration is 30 seconds, this value can be modified):
      `flow_id, dttm_fist, dttm_last, machine_name, protocol_name, packets_count, bytes_send, bytes_receive, source_ip, dest_ip, packet_size_64, packet_size_128, packet_size_256, packet_size_512, packet_size_1024, packet_size_1024p`
* `flow_id`: id of the flow (uuid)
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

**Example**: 
`netmon-2019-03-07-154900.txt`
```
flow_id=5db20e6a-5c20-466e-8f70-ff52fc6e020c, dttm_fist=2019-03-07 15:49:15.456, dttm_last=2019-03-07 15:49:17.358, machine_name=PC-231, protocol_name=HTTP, packets_count=3, bytes_send=123, bytes_receive=638, source_ip=192.168.76.133, dest_ip=10.45.75.135, packet_size_64=0, packet_size_128=0, packet_size_256=2, packet_size_512=1, packet_size_1024=0, packet_size_1024p=0
flow_id=090d39b5-6ec9-48d4-93ec-06f4e975efbd, dttm_fist=2019-03-07 15:49:14.241, dttm_last=2019-03-07 15:49:19.957, machine_name=PC-231, protocol_name=HTTP, packets_count=7, bytes_send=453, bytes_receive=9785, source_ip=192.168.76.133, dest_ip=10.45.75.124, packet_size_64=0, packet_size_128=1, packet_size_256=1, packet_size_512=3, packet_size_1024=2, packet_size_1024p=0
```

# Week 7, Week 8
  Build ELK system
* Deploy Elasticseach
* Deploy Kibana, configure Kibana to work with Elasticsearch
* Deploy Logstash on client, configure Logstash to work with Elasticsearch
* Configure Logstash can use and parse output files of `netmon`
* Create Kibana dashboard with charts: Client list table (table chart), Throughput total (line chart), Throughput by client (line chart), Packet size percentile (percentile chart), Protocols Volume (pie chart)

# Week 9
  Report, evaluation, complete the project

  Backup time

