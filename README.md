# Azure NAT Gateway with AlmaLinux Private VM

Lab documentation by **Saranya T** | Region: Canada Central | Resource group: `saranya-rg`

---

## 1. Concept

**What it is**
- Azure NAT Gateway is a managed service that gives private subnet resources outbound internet access.
- It translates private IP addresses to a shared public IP for outgoing traffic only.

**Why it matters**
- Private VMs reach the internet without holding a public IP of their own.
- Inbound connections from the internet are blocked, which reduces the attack surface.
```

## 3. How It Works in Real Time

- The private VM has no public IP, so it cannot be reached directly from the internet.
- When the private VM sends a request (for example, `yum update` or `curl ifconfig.me`), the traffic goes through the NAT Gateway.
- The NAT Gateway replaces the private source address with the shared public IP, sends the request, and routes the reply back to the VM.
- Admins reach the private VM only through the jumpbox in the public subnet, which is a secure hop.

## 4. Components

- Resource group: `saranya-rg`
- Virtual network: `saranya-vnet` (10.0.0.0/16)
- Public subnet: `saranya-public-subnet` (10.0.1.0/24), with NSG `saranya-public-nsg` (SSH, HTTP, RDP, ICMP)
- Private subnet: `saranya-private-subnet` (10.0.2.0/24), with NSG `saranya-private-nsg` (SSH, ICMP from VirtualNetwork)
- Jumpbox: `jumpbox-1` (public IP, AlmaLinux 9)
- Private VM: `saranya-private-vm` (AlmaLinux 9, no public IP)
- NAT Gateway: `saranya-natgw` (Standard, attached to the private subnet)
- Public IP for NAT: `saranya-nat-ip` (Standard, static)

## 5. Use Cases

- Patching and updates: private servers run `yum update` without being exposed to the internet.
- Downloading packages or container images from external repositories.
- Calling external APIs from backend services that must stay private.

## 6. Advantages

- **Security:** private VMs have no public IP and accept no unsolicited inbound traffic.
- **Fixed outbound IP:** external services can allow-list one static address.
- **Scalability:** a single NAT Gateway handles many outbound connections without extra configuration.

## 7. Disadvantages

- **Outbound only:** inbound access still needs a jumpbox, load balancer, or VPN.
- **Cost:** the gateway and its public IP are billed while they exist.
- **Single-zone option:** the Standard SKU supports zonal deployment only; the Standard V2 SKU is needed for zone redundancy.

## 8. Lab Steps (Summary)

1. Create resource group `saranya-rg` in Canada Central.
2. Create virtual network `saranya-vnet` (10.0.0.0/16) with a public subnet and a private subnet.
3. Create NSGs and attach them to the matching subnets.
4. Deploy `jumpbox-1` in the public subnet with a public IP.
5. Deploy `saranya-private-vm` in the private subnet with no public IP.
6. Create public IP `saranya-nat-ip` (Standard) and NAT Gateway `saranya-natgw`.
7. Associate the NAT Gateway with the private subnet.
8. Verify: SSH into the jumpbox, then into the private VM, and run `curl ifconfig.me` and `yum update`. The output should show the NAT public IP.

## 9. Cleanup

```bash
az group delete --name saranya-rg --yes --no-wait
```

---

**GitHub:** [saranya149](https://github.com/saranya149)
