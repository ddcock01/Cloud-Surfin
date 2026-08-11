**

A central hub that provides transitive peering between thousands of Virtual Private Clouds (VPCs) and your on-premises environments. 

- Fundamentally regional but can connect across different regions, making a global network of VPC connections.
    
- Uses route tables to control and limit which VPCs can communicate with each other.
    
- Integrates and routes traffic between VPCs, VPN connections, and AWS Direct Connect (DX) Gateways
    

Key Sub-Features

- Site-to-Site VPN ECMP (Equal-Cost Multi-Path routing): This is a routing strategy that allows packets to be forwarded over multiple “best paths” simultaneously.
    

- ECMP = a bundle of different paths with different bandwidths.
    

- Cross-Account Sharing via RAM: allows the sharing of Transit Gateway with other AWS accounts via the AWS Resource Access Manager (RAM)
    
- Multicast Support: Only service that enables IP multicast
    

- Uses IGMP (Internet Group Management Protocol)
    

- Dynamic host joins/leaves
    
- Static API group membership
    
- Nitro-based EC2 instances
    

- Media streaming
    
- Financial Data Feeds
    

- Transit Gateway X Direct Connect Gateway (DXGW): 
    

- Couple Transit Gateway with Direct Connect Gateway via Transit Virtual Interface (Transit VIF)
    

- Private VIF coupled with VGW or DXCW connects 10 VPCs max
    
- Transit VIF coupled with TGW connects hundreds/thousands of VPCs and on-premise networks via Direct Connect
    

- Transit Gateway Flow Logs: 
    

- Survey the network traffic data flowing through your Transit Gateway via VPC Flow Logs.
    

- Troubleshoot connectivity issues
    
- Capture IP traffic metrics
    

- Security analysis
    
- Compliance/auditing
    
- Performance improvement
    

- Publish logs to CloudWatch Logs, Amazon S3, or Amazon Kinesis Data Firehose
    

  
  

|   |   |   |
|---|---|---|
|Feature|VPC Peering|AWS Transit Gateway|
|Topology|Mesh (1-to-1)|Hub-and-Spoke|
|Transitive Routing|❌ No|✅ Yes|
|Edge Connectivity|Standard (No direct VPN/DX aggregation)|✅ Centralized VPN, Direct Connect, SD-WAN|
|Multicast|❌ No|✅ Yes|
|Cost Model|Free (Only pay for cross-AZ/Region data)|Hourly attachment fee + Data processing ($/GB)|
|Best Choice When...|Connecting 2–3 VPCs with high data bandwidth|Connecting 5+ VPCs, multiple accounts, or complex hybrid routing|



**