---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Configuring source NAT for outbound traffic on IBM Cloud
{: #configure-source-nat-for-outbound-traffic}

Learn how to use {{site.data.keyword.vpx_full}} to route outbound traffic through source network address translation (NAT) on {{site.data.keyword.cloud_notm}}.
{: shortdesc}

Network address translation (NAT) remaps one IP address space into another. This procedure is done by modifying network address information in the IP header of packets while they are in transit across a traffic routing device.

You can use your {{site.data.keyword.vpx_full}} appliance to route outbound traffic from your client machines though NAT. To do so:

1. Go to **System > Network > Routes**, and navigate to the **RNAT** tab. Click **Configure RNAT**.

2. Specify the source subnet (and mask) to which you want to apply RNAT and click **OK**.

The Internet-bound traffic that is sourced from any IP in this subnet now uses NAT for traffic on the Citrix NetScaler’s public IP address.
