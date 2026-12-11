---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: citrix-netscaler-vpx


---

{{site.data.keyword.attribute-definition-list}}

# Ordering an SSL certificate for Citrix NetScaler VPX on IBM Cloud
{: #order-an-ssl-certificate}

Learn how to order an SSL certificate for {{site.data.keyword.vpx_full}} on {{site.data.keyword.cloud_notm}} to encrypt traffic between client and server applications.
{: shortdesc}

Secure Sockets Layer (SSL) is a technology that encrypts traffic between the client application and the server application. SSL is accomplished by using a public and private key system that uses an SSL certificate.

SSL certificates contain the server’s public key and the dates for which the certificate is valid. Additionally, they also contain a valid hostname and the issuing certificate authority’s signature.

{{site.data.keyword.cloud}} offers certificates that can be acquired and purchased without having to go through a third-party site.

{{site.data.keyword.cloud_notm}} offers yearly and bi-yearly SSL certificates for customers that offer various benefits, including:

* Full authentication for business identity and domain ownership verification
* 40- to 256-bit encryption on all online transactions
* Daily website malware scanning to ensure that both your site and your customers are protected

If you are running multiple domains, an SSL certificate can be purchased for each domain.

To order an SSL certificate for use with your {{site.data.keyword.vpx_full}}, follow these steps:

1.	In VPX shell CLI, display the CSR text by opening the CSR file that is previously created in the step [Create keys and generate the Certificate Signing Request (CSR)](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-create-keys-and-generate-the-certificate-signing-request-csr-):

	```sh
	root@IBMADC690867-s6dr# cat certreqnss6dr.csr
	-----BEGIN NEW CERTIFICATE REQUEST-----
	MIIC5jCCAc4CAQAwgaAxCzAJBgNVBAYTMRcwFQYDVQQIEw5Ob3J0aCBDYXJv
	bGluYTEPMA0GA1UEBxMGRHVyaGFtMQwwCgYDVQQKEwNJQk0xDDAKBgNVBAsTA0hT
	TTEoMCYGA1UEAxMfaHNW50Ny5wcm9qZWN0Z29sZGZpbmNoLm5ldDEhMB8G
	CSqGSIb3DQEJARYSanBtb25nZUBjci5pYm0uY29tMIIBIjANBgkqhkiG9w0BAQEF
	/pXQN+a55HhWmnyj5gThAprOoN8DeiVN+1HI+PA+g1
	r4+8dKA1xz+jPhWDQgQYb3Wnh8VK8Ouids6uFnsoc3KDymbzoWZYctp8PA6uBzJ/
	25RGiZquRu9MYJIWkQ46WQ14PoJ8BiYuJa/N6L47+Jr2vaCntmXBU4rFrjctHqq8
	Hct9q5OVYXbYLQB+MM3gYyyFBQpZ1sHZD4D6K3AISRGsOE9rrovGjUfO8mLKE6a
	AQEFBQADggEBAMe+kmdPNtt8LOpaAy+u5i9GpgHfH5zW2sX4Lj7srkqwmyxavqjE
	XvM9PPudXV9OCUWewtlm/Eqo1pYIRudFBrjg5UJyKpM4sWWdKIrTk8RZusdOUvKU
	0vBRJRJ3Yy/1olXFO05FFSotAyB9P5v9siMwdWUhM9pSiGwoNXCB74m2sxgUh10J
	H0IvDl3SL4ptosV10KJtbOiO/YV9XXNaW8/X/2uM9Y3stcnSvzJGrFlPmbhK7Vsd
	uL6/wSnV1E70CDT+KPPapzVJr/S8nP5xHVVl/5/JUGZa8rx01g9EBmX36H3T
	kHD85XOkSI4y04Y3t6pMVbIAz0vipOmHYlM=
	-----END NEW CERTIFICATE REQUEST-----
	```

2.	Copy the content of the file that starts with `---BEGIN NEW CERTIFICATE REQUEST---` all the way to `---END NEW CERTIFICATE REQUEST---`.

3.	Follow [these instructions](/docs/secrets-manager?topic=secrets-manager-public-certificates&interface=ui) to place the order, pasting your CSR file text in the appropriate field. In the following example, `RapidSSL 1 Year` was chosen.

	As shown, the system processes and interprets the CSR text, then displays certificate request details in the following page.

	Make sure to select a valid email account and domain or subdomain because this validation process is the designated method to validate the ownership of the domain.

	Confirm your order details and click **Place Order**.

4. You will receive an order confirmation with the details of the certificate request to the account that you indicate.

	Click the link in the email to approve the domain validation request and the SSL request is ready to begin fulfillment.
