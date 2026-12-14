---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Deploying and configuring IBM Cloud HSM with Citrix NetScaler VPX
{: #deploying-and-configuring-the-ibm-hardware-security-module-hsm-with-citrix-netscaler-vpx}

Learn how to integrate an IBM Cloud hardware security module (HSM) with {{site.data.keyword.vpx_full}} to generate the cryptographic material for a certificate.
{: shortdesc}

This step-by-step procedure guides you through integrating the HSM with {{site.data.keyword.vpx_full}}. The two services can then communicate and generate the cryptographic material that is required to create a certificate.

## About the deployment
{: #about-hsm}

This deployment was built and tested with the following component specifications:

| NetScaler VPX Version & Build	| HSM Software Version | HSM Firmware version | HSM Client Version |
| ------------- | ------------- | ------------- | ------------- |
| NS12.1: Build 48.13.nc | 6.2.2-5 | 6.10.9 | 6.2.2 |
{: caption="Component specifications" caption-side="bottom"}

## Logical topology
{: #topology-local}

The following diagram shows the network traffic flow for the SSL offload use case. This diagram provides a visual and logical perspective of the trust link and the configuration between VPX and the HSM appliance.

## What you accomplish
{: #what-you-accomplish}

In this step-by-step guide you learn how to deploy and configure an HSM with a {{site.data.keyword.vpx_full}}:

| Task | Description |
| ---- | ----------- |
| [Order a Hardware Security Module (HSM)](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-order-the-ibm-hardware-security-module-hsm-) | First, you order an HSM. |
| [Order a {{site.data.keyword.vpx_full}}](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-order-a-citrix-netscaler-vpx) | If you haven't already, order a {{site.data.keyword.vpx_full}}. |
| [Initialize the HSM](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-initialize-ibm-hardware-security-module-hsm-) | Most configurations require initialization of the HSM device. Without this step, you can run only certain `show` commands. |
| [Create a partition](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-create-a-partition) | A partition is a logical and independent space that is associated or attached to the client requesting or creating cryptographic objects in the HSM engine. |
| [Install the HSM client software](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-install-the-ibm-hardware-security-module-hsm-client-software) | In this subsection, VPX is installed with the software and utilities that are required to interact with the HSM. |
| [Establish the Network Trust Link (NTL)](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-establish-a-network-trust-link-ntl-) | A Network Trust Link (NTL) is a secure channel for the Hardware Security Module (HSM) and the client to communicate. |
| [Create the keys and generate the Certificate Signing Request (CSR)](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-create-keys-and-generate-the-certificate-signing-request-csr-) | In this subsection, you create a key pair that is used to generate a Certificate Signing Request (CSR) and request a certificate with it. |
| [Order the certificate](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-order-an-ssl-certificate) | Order an SSL certificate for your {{site.data.keyword.vpx_full}}. |
| [Retrieve and transfer the certificate](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-retrieve-and-transfer-the-certificate) | Retrieve the SSL certificate ordered earlier and leave everything ready for its installation and configuration in the next step-by-step guide. |
{: caption="Configuring an HSM" caption-side="top"}
