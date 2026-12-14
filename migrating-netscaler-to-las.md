---
copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords: order, citrix, vpx, overview

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Update your NetScaler license on IBM Cloud Classic by April 2026
{: #transition-netscaler-to-las}

Citrix is retiring file-based licensing on 15 April 2026. Update your NetScaler VPX instances on {{site.data.keyword.cloud_notm}} Classic to License Activation Service (LAS).
{: shortdesc}

All NetScaler VPX instances running on IBM Cloud Classic infrastructure must transition to LAS to remain licensed, compliant, and supported.

The following information provides guidance for provisioning new or reloaded NetScaler instances, renewing annual LAS licenses, and transitioning existing VPX appliances from file-based licensing to LAS. To enable LAS, IBM Support activates the required Citrix Cloud components on your behalf.

As you plan your upgrade, consider the following service impacts:

* The required actions require appliance reboots, resulting in temporary service disruption.
* The update can't be performed on a live system and must be completed during a scheduled maintenance window.
* Completing the licensing transition requires coordination between your appliance administrator and IBM Support to exchange the information that is needed to generate the new licensing data.

Customers are encouraged to begin planning for the required maintenance window and associated downtime as early as possible.
{: note}

## Key milestones
{: #milestones}

Complete the following milestones before 10 April 2026 to help ensure uninterrupted license validation and continued support.

* **Milestone 1** (_performed by Customer_): Starts 3 February 2026

   [Upgrade to the minimum supported software version](#upgrade-to-minimum-supported-software-version)

* **Milestone 2** (_performed by Customer and IBM Support)_: Start anytime after completing Milestone 1 and receiving a "VPX License Transition" support case for each VPX instance. Mandatory completion by 10 April 2026.

   [Install and activate the new VPX license activation file (blob)](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-transition-netscaler-to-las&interface=ui#transition-netscaler-to-las-ui){: ui}

   [Install and activate the new VPX license activation file (blob)](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-transition-netscaler-to-las&interface=cli#transition-netscaler-to-las-ui){: cli}

Starting 5 February 2026, IBM will create separate support cases for each VPX instance that you own. To complete the LAS transition, you must communicate with IBM Support through these cases to submit your NetScaler activation request files and receive the corresponding license activation files. IBM Support is also available to assist with the software upgrade process, if needed.
{: important}

## Milestone 1: Upgrading to the minimum supported software version
{: #upgrade-to-minimum-supported-software-version}

Your VPX must run one of the following software versions or later. Appliances running earlier versions cannot install or validate the new license activation file.

- NetScaler 14.1: Version 14.1 build 51.80 or later
- NetScaler 13.1: Version 13.1 build 60.29 or later
- NetScaler 13.1: Version 13.1 build 37.247 (FIPS) or later

If your NetScaler appliance doesn't meet these requirements, upgrade before activating LAS. For more information, see [Upgrading your Citrix Netscaler VPX](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-upgrading-your-citrix-netscaler-vpx).
{: attention}

Your administrator must:

* Confirm the current software version
* Perform the upgrade, including any required reboots
* Validate system operation post-upgrade

## Milestone 2: Installing and activating the new VPX license activation file in the GUI
{: #transition-netscaler-to-las-ui}
{: ui}

To transition NetScaler licensing to LAS:

1. Log in to the NetScaler ADC GUI.
1. Browse to **System > Licenses > ADC License**, then click **LAS Offline Activation**.

   This action generates an activation request file, which contains unique identity information for the NetScaler instance.

1. In the **Generate NetScaler offline activation request file** section, click **Generate**.
1. After the file is generated, click **Download** to save it to your local system.

   The activation request file expires after 7 days.
   {: important}

1. To request a license activation file for your NetScaler, open the IBM-provided support case titled "VPX License Transition" and provide the following information:

   * Subject: LAS Transition
   * VPX instance details, such as your NetScaler IP, version, hostname, and serial if available.
   * Attach the LAS activation request file that you generated.

   Do not open a new support case. Use the case provided by IBM Support only. To view support cases, log in to the IBM Support site at [https://cloud.ibm.com/unifiedsupport/cases](https://cloud.ibm.com/unifiedsupport/cases){: external} and click **Cases > View your cases**.
   {: remember}

   IBM Support registers the NetScaler with Citrix, obtains a license activation file, and attaches the activation file to your support case.

   The activation file expires after 1 year.
   {: note}

1. Upload the LAS activation file:

   1. Return to the NetScaler ADC GUI (**System > Licenses > ADC License**, then click **LAS Offline Activation**).
   1. In the **Upload NetScaler activation file** section, click **Upload File**.
   1. Select the activation file that you received from IBM Support.
   1. Click **Yes** to confirm the activation.
   1. If prompted, click **Reboot** for the license to take effect.

      A reboot isn't required in the following scenarios:
        * You are switching from file-based licensing to LAS and the entitlement remains unchanged.
        * You are renewing an existing LAS license and the entitlement remains unchanged.

1. This step concludes the license transition to LAS. To verify license activation, go to **System > Licenses**.

## Milestone 2: Installing and activating the new VPX activation file from the CLI
{: #transition-netscaler-to-las-cli}
{: cli}

To install and activate the new VPX activation file from the NetScaler CLI, follow these steps:

1. To generate the LAS activation request file (blob), enter the following command:

   ```sh
   show ns licenseactivationdata
   ```
   {: pre}

1. The generated activation file appears in the following path:

   ```sh
   /nsconfig/license/<FileName>
   ```
   {: pre}

1. Copy the activation file from NetScaler to your local system by using the Secure Copy command (SCP).

   ```sh
   scp nsroot@<NSIP>:/nsconfig/license/NS_activation_blob.tgz .
   ```
   {: pre}

   The activation request file expires after 7 days.
   {: note}

1. Open the IBM-provided support case titled "VPX License Transition" and provide the following information:

   * Subject: LAS Transition
   * VPX instance details, such as NetScaler IP, version, hostname, and serial if available.
   * Attach the activation request file that you generated.

   IBM Support registers the request in Citrix Cloud LAS, generates the LAS activation file, and provides it to you through your IBM Support case.

   The activation file expires after 1 year. Complete the activation within this time frame. If the activation file expires, the VPX becomes unlicensed and can stop traffic processing.
   {: note}

1. To upload the activation file that you receive from IBM Support, enter the following commands:

   ```sh
      # Copy the activation file from your local system to the following NetScaler directory
   scp NS_activation_blob.tgz nsroot@<NSIP>:/nsconfig/license
   ```
   {: pre}

    ```sh
      # Run the following command to activate the license on your NetScaler
   apply ns laslicense -filename NS_activation_blob.tgz -filelocation /nsconfig/license -fixedBandwidth
   ```
   {: pre}

1. Reboot the device if prompted.

   A reboot isn't required in the following scenarios:
     * You are switching from file-based licensing to LAS and the entitlement remains unchanged.
     * You are renewing an existing LAS license and the entitlement remains unchanged.

1. To verify LAS licensing, enter the following commands:

   ```sh
   show ns license
   ```
   {: pre}

   ```sh
   show ns laslicense
   ```
   {: pre}
