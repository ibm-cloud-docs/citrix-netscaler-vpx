---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx


---

{{site.data.keyword.attribute-definition-list}}

# Enabling Citrix NetScaler VPX features for IPsec VPN
{: #enable-required-features-in-vpx}

Enable {{site.data.keyword.vpx_full}} features for an IPsec VPN by configuring Layer 3 mode and Cloud Bridge.
{: shortdesc}

To do so, follow these steps:

1.	Access the VPX GUI (graphical user interface).
2.	Browse to **System > Settings > Configure Modes** and enable **Layer 3 Mode (IP Forwarding)**.
3.	Go to **System > Settings > Configure Advanced Features** and enable **Cloud Bridge**.

To enable these features in the CLI, run the following commands:

```sh
> enable ns feature CloudBridge
> enable ns mode L3

```

See [Managing your Citrix Netscaler VPX](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-managing-your-citrix-netscaler-vpx#connecting-to-the-netscaler) for extra instructions on connecting to the NetScaler with the GUI or SSH.
