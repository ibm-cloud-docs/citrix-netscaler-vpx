---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx


---

{{site.data.keyword.attribute-definition-list}}

# Configuring DNS records for Citrix NetScaler VPX on IBM Cloud
{: #check-and-configure-the-dns-record}

Learn how to check and configure DNS records by using {{site.data.keyword.cis_full}} for {{site.data.keyword.vpx_full}}, and ensure that a record exists for your FQDN.
{: shortdesc}

In this step-by-step example, the DNS service from {{site.data.keyword.cis_full}} is used to manage the DNS zone and its records. In this case, you must ensure that a record is created for the FQDN being used. The record must point to the public address to be configured in the {{site.data.keyword.vpx_full}} virtual server.

The static public IP to be used with the Citrix VPX can be retrieved from the IBM Cloud catalog from the [Device List](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-managing-your-citrix-netscaler-vpx#locating-netscaler-details-in-the-customer-portal) and then selecting the name of your {{site.data.keyword.vpx_full}}.
