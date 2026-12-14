---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords: ipsec, vpn, tunnel

subcollection: citrix-netscaler-vpx


---

{{site.data.keyword.attribute-definition-list}}

# Verifying the VPN tunnel connection with Citrix NetScaler VPX
{: #verifying-vpn-tunnel-connection}

Learn how to verify the operational status of your VPN connection with {{site.data.keyword.vpx_full}} on {{site.data.keyword.cloud_notm}} by using procedures and commands.
{: shortdesc}

1.	Confirm the VPN status in VPX by going to **System > CloudBridge Connector > IP Tunnels**.

    The Status must reflect an **UP** state in the respective IP tunnel entry (**IPsec_tunnel1** in this example.)

    To confirm the status of the VPN connection by using the CLI, run the following command:

    ```sh
    > show iptunnel
    1) Domain.......:               0
      Name.........:  IPsec_tunnel1 (TUN1)
      Remote.......:  10.115.168.144   Mask......: 255.255.255.255
      Local........:  10.143.220.106   Encap.....:  10.143.220.106
      Protocol.....:           IPSEC   Type......:               C
      IPsec Profile Name.......:  IPsec_Profile1
      IPsec Tunnel Status......:              UP
      Number of PBRs ..........:               1

      Done

    ```

2.	Confirm the VPN status in VRA by running the following command in the CLI to confirm the VPN state:

    ```sh
    $ show vpn ipsec sa
    Peer ID / IP                            Local ID / IP
    ------------                            -------------
    10.143.220.106                          10.115.168.144

    Tunnel  Id          State  Bytes Out/In   Encrypt       Hash      DH A-Time  L-Time
    ------  ----------  -----  -------------  ------------  --------  -- ------  ------
    1       1           up     0.0/0.0        aes256        sha1      2  18466   86400
    ```

3.	Test your VPN connectivity by issuing a ping from the VSI behind the Citrix VPX to the VSI in the remote (Virtual Router Appliance) side:

    ```sh
    >ping 10.115.72.237

    Pinging 10.115.72.237 with 32 bytes of data:
    Reply from 10.115.72.237: bytes=32 time=37ms TTL=63
    Reply from 10.115.72.237: bytes=32 time=36ms TTL=63
    Reply from 10.115.72.237: bytes=32 time=35ms TTL=63
    Reply from 10.115.72.237: bytes=32 time=35ms TTL=63

    Ping statistics for 10.115.72.237:
        Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
    Approximate round trip times in milli-seconds:
        Minimum = 35ms, Maximum = 37ms, Average = 35ms
    ```
