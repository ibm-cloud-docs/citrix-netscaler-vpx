---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Updating client browser proxy settings for Citrix NetScaler VPX
{: #update-the-proxy-settings-on-the-client-machine-s-internet-browser-optional-}

Learn how to update client browser proxy settings, an optional step in configuring forward proxy traffic redirection with {{site.data.keyword.vpx_full}}.
{: shortdesc}

To do so, follow these steps:

1. Go to **Internet Options** in your browser settings and configure it to use a proxy server for outgoing requests.
2. Use the IP address of your cache redirection virtual server that was defined in previous steps as your proxy.

These proxy settings might not be necessary if the {{site.data.keyword.vpx_full}} appliance is in the direct layer 3 path between client machines and the internet.
{: note}
