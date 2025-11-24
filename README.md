# Arista EVPN-VXLAN Multicast Example

This project provides an example EVPN-VXLAN multicast topology using Arista vEOS-lab and cEOS-lab. The example demonstrates multicast forwarding across an EVPN-VXLAN fabric using IGMP Proxy and Optimised Inter-Subnet Multicast (OISM).

## System Information

| Image    | Platform Used | EOS Version |
|----------|---------------|-------------|
| vEOS-lab | EVE-NG        | 4.35.0F     |
| cEOS-lab | Containerlab  | 4.35.0F     |

**Topology Diagram**

![Topology Diagram](topology.png)

## Devices

| Hostname | Description                      |
|----------|----------------------------------|
| spine-01 | Spine and route server           |
| spine-02 | Spine and route server           |
| leaf-01  | Compute leaf and VTEP            |
| leaf-02  | Compute leaf and VTEP            |
| leaf-03  | Compute leaf and VTEP            |
| leaf-04  | Compute leaf and VTEP            |
| leaf-05  | Border leaf and PIM EVPN gateway |
| leaf-06  | Border leaf and PIM EVPN gateway |
| host-01  | Host (iperf)                     |
| host-02  | Host (iperf)                     |
| host-03  | Host (iperf)                     |
| wan-01   | WAN router and RP                |

## Network Configuration

### VLANs

| VLAN | VNI   | MAC-VRF Route Target | Subnet           | VRF  | Devices      |
|------|-------|----------------------|------------------|------|--------------|
| 100  | 20100 | 21000:21000          | 172.16.100.0/24  | None | Compute leaf |
| 201  | 20201 | 20201:20201          | 172.16.201.0/24  | TEST | Compute leaf |
| 202  | 20202 | 20202:20202          | 172.16.202.0/24  | TEST | Compute leaf |
| 203  | N/A   | N/A                  | 172.16.203.0/24  | None | wan-01       |

### VRFs

| VRF  | VNI   | IP-VRF Route Target | Devices                |
|------|-------|---------------------|------------------------|
| TEST | 30001 | 30001:30001         | Compute and border leaf |

### Underlay Multicast Groups

| Item     | Value                                      |
|----------|--------------------------------------------|
| VLAN 100 | 232.0.0.100 (IGMP Proxy only)              |
| VRF TEST | 232.0.0.1 (Optimised Inter-Subnet Multicast) |

## Multicast Testing with iperf

### Subscriber (Server)

```
cli vrf HOST
bash
sudo iperf -s -u -B 239.1.1.1 -i 1 -p 51000
```

### Publisher (Client)

```
cli vrf HOST
bash
sudo iperf -c 239.1.1.1 -u -B 172.16.201.12 -i 1 -t 30 -b 2m -p 51000 -T 5 -l 1000
```

## Transfer of Information (TOI)

- https://www.arista.com/en/support/toi/eos-4-26-0f/14669-layer-2-multicast-evpn
- https://www.arista.com/en/support/toi/eos-4-25-1f/14670-multicast-evpn-irb
- https://www.arista.com/en/support/toi/eos-4-26-2f/14832-multicast-evpn-transit
- https://www.arista.com/en/support/toi/eos-4-27-0f/14850-multicast-evpn-mlag
- https://www.arista.com/en/support/toi/eos-4-27-1f/14899-pim-external-gateways-pegs
