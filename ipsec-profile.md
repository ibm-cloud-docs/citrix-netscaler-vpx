---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx


---

{{site.data.keyword.attribute-definition-list}}

# Creating an IPsec profile for Citrix NetScaler VPX on IBM Cloud
{: #creating-ipsec-profile}

Learn how to create an IPsec profile with security parameters for establishing connections with {{site.data.keyword.vpx_full}} on {{site.data.keyword.cloud_notm}}.
{: shortdesc}

To create a profile, follow these steps:

1.	Go to **System > CloudBridge Connector > IPsec Profile** and click **Add**.
2.	Enter the following parameters:
    *	**Name**
    *	**Encryption Algorithm**
    *	**Hash Algorithm**
    *	**Lifetime**
3.	Select the appropriate **IKE Protocol Version**.
4.	Check **Perfect Forward Secrecy** if wanted.
5.	Check **Pre-Shared Key Exists** and enter the PSK in the **Value** field.
6.	Click **Create**.

To create an IPsec profile in the CLI, use the following syntax:

   ```sh
   > add ipsec profile IPsec_Profile1 -ikeVersion V1 -encAlgo AES256 -hashAlgo HMAC_SHA1 -lifetime 86400 -psk ipsecpskvpxvra
   ```
