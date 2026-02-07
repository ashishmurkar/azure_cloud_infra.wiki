<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Reserved IP CIDR in Subnets&nbsp;</h1><h2>1. Overview</h2><p>When a subnet is created in any cloud platform, <strong>not all IP addresses within the CIDR range are usable</strong>. Cloud providers automatically <strong>reserve a set of IP addresses</strong> from every subnet for internal networking purposes. These reserved IPs <strong>cannot be assigned</strong> to virtual machines, load balancers, private endpoints, or any other customer-managed resources.</p><p>This concept is commonly referred to as <strong>Reserved IP CIDR in a Subnet</strong>.</p><hr><h2>2. Purpose of Reserved IP Addresses</h2><p>Cloud providers reserve IP addresses to operate and manage the underlying network infrastructure, including:</p><ul><li><p>Virtual routing and forwarding</p></li><li><p>Default gateway functionality</p></li><li><p>Internal DNS services</p></li><li><p>Metadata services</p></li><li><p>High availability and fault tolerance mechanisms</p></li></ul><p>Although these services are not directly visible to users, they rely on reserved IPs to function correctly.</p><hr><h2>3. General Rule (Applies to All Clouds)</h2><p>Across all major cloud platforms:</p><ul><li><p>The <strong>first few IP addresses</strong> of a subnet are reserved</p></li><li><p>The <strong>last IP address</strong> of a subnet is reserved</p></li><li><p>Reserved IPs reduce the number of usable addresses</p></li></ul><blockquote><p><strong>Important:</strong> Total IPs ≠ Usable IPs</p></blockquote><hr><h2>4. Cloud Provider–Specific Details</h2><h3>4.1 Google Cloud Platform (GCP)</h3><p><strong>Reserved IPs per subnet:</strong> 5</p><p>For a subnet <code inline="">10.0.0.0/24</code>:</p>
IP Address | Purpose
-- | --
10.0.0.0 | Network address
10.0.0.1 | Default gateway
10.0.0.2 | Reserved
10.0.0.3 | Reserved
10.0.0.4 – 10.0.0.254 | Usable
10.0.0.255 | Broadcast

<html>
<body>
<!--StartFragment--><h3 data-pm-slice="1 1 []"><span>4.2 Microsoft Azure</span></h3><p><strong><span>Reserved IPs per subnet:</span></strong><span> 5</span></p><p><span>For a subnet </span><code><span>10.1.0.0/24</span></code><span>:</span></p>
IP Address | Purpose
-- | --
10.1.0.0 | Network address
10.1.0.1 | Default gateway
10.1.0.2 | Azure DNS
10.1.0.3 | Azure internal services
10.1.0.4 – 10.1.0.254 | Usable
10.1.0.255 | Reserved

<div><hr></div><h3></h3><!--EndFragment-->
</body>
</html>

<hr><h3>4.3 Oracle Cloud Infrastructure (OCI)</h3><p>OCI reserves fewer IPs compared to Azure and GCP, but still blocks essential addresses.</p><p><strong>Typically reserved:</strong></p><ul><li><p>Network address</p></li><li><p>Default gateway</p></li><li><p>DNS service</p></li><li><p>Broadcast address</p></li></ul><p>For a subnet <code inline="">10.0.1.0/24</code>, at least <strong>3–4 IP addresses</strong> are always reserved.</p><h2></h2></body></html><!--EndFragment-->
</body>
</html>