---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Requesting a private subnet for Citrix NetScaler VPX on IBM Cloud
{: #request-a-private-subnet}

Learn how to request a private subnet for {{site.data.keyword.vpx_full}} on {{site.data.keyword.cloud_notm}} to enable a forward-proxy configuration with virtual IP addresses.
{: shortdesc}

In most deployments, the {{site.data.keyword.vpx_full}} appliance is deployed in a reverse-proxy configuration. However, to configure the VPX with a forward-proxy configuration, Virtual IP addresses (VIPs) are needed because the configuration exists on a private network instead of a public one.

Open a Support case with the {{site.data.keyword.cloud}} Support team and request that a private network for your {{site.data.keyword.vpx_full}} appliance is added to your account. You require at least two private addresses, so request a private subnet size of at least /29
