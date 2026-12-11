---
copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords: renewal, license, citrix, vpx, las

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Action required: Renew your NetScaler VPX license on IBM Cloud
{: #license-renewal}

Annual renewal of NetScaler VPX licenses is required to maintain compliance and ensure uninterrupted service on {{site.data.keyword.cloud_notm}}. Renewals begin 7 December 2026.
{: shortdesc}

To check your current license status and expiration information:

* **CLI:** Run either `show ns license` or `show ns laslicense`. Review the output for license status, entitlement details, and expiration information.
* **GUI:** Navigate to **Configuration > System > Licenses** (or **Configuration > System > Licenses > Manage Licenses** for Flexed/Pooled licenses) to inspect license status and any expiration alerts.

To avoid license expiration and potential service impacts, all customers should review their current license status and complete the renewal process before their license expiration date.

As you plan for license renewal, consider the following service impacts:

* License renewals require coordination between your appliance administrator and IBM Support.
* The renewal process requires generation and submission of a new License Activation Service (LAS) activation request file.
* The issued LAS activation file is valid for **one year** and must be renewed annually.
* While most renewals do not require a reboot when entitlement remains unchanged, customers should schedule a maintenance window in case operational changes are required. For the scenarios in which a reboot is not required, see [Milestone 2](#license-renewal-install-activation-file).

Customers are encouraged to begin the renewal process early to avoid delays and ensure uninterrupted license validation.
{: note}

## Milestone 1: Upgrade to the minimum supported software version
{: #license-renewal-upgrade}

Performed by Customer | Start: 7 December 2026

Your VPX must run one of the following software versions or later:

* Citrix NetScaler ADC and Citrix NetScaler Gateway 14.1-73.57 and later releases
* Citrix NetScaler ADC and Citrix NetScaler Gateway 13.1-64.39 and later releases of 13.1
* Citrix NetScaler ADC 14.1-FIPS 14.1-73.58 FIPS and later releases of 14.1-FIPS
* Citrix NetScaler ADC 13.1-FIPS and 13.1-NDcPP 13.1-37.293 and later releases of 13.1-FIPS and 13.1-NDcPP

If your NetScaler appliance doesn't meet these requirements, upgrade before activating LAS. For more information, see [Upgrading your Citrix NetScaler VPX](/docs/citrix-netscaler-vpx?topic=citrix-netscaler-vpx-upgrading-your-citrix-netscaler-vpx).
{: attention}

Your administrator must:

* Confirm the current software version.
* Perform the upgrade, including any required reboots.
* Validate system operation post-upgrade.

## Milestone 2: Install and activate the new VPX license activation file (blob)
{: #license-renewal-install-activation-file}

Performed by Customer and IBM Support | Start anytime after completing Milestone 1 and receiving a "VPX Annual License Renewal" support case for each VPX instance

The renewal process must be completed before the license expiration date to avoid any service disruption.

Starting 7 December 2026, IBM will create separate support cases for each VPX instance that you own. To complete the annual license renewal process, you must communicate with IBM Support through these cases to submit your NetScaler activation request files and receive the corresponding license activation files. IBM Support is also available to assist with the software upgrade process, if needed.
{: important}

Monitor and manage your license activation file to ensure continuous operation. To avoid a service interruption, check your license status regularly, and renew before the **Upcoming Renewal** date.

To renew NetScaler licensing:

1. Initiate the renewal:
   1. Log in to the NetScaler VPX management GUI.
   1. Navigate to **System > Licenses > LAS Offline Activation**.
   1. Review the current license status and renewal date.
   1. Click **Renew Now**. The appliance launches the LAS Offline renewal workflow.
1. Generate the offline activation request:
   1. Follow the prompts to generate a new offline activation request.
   1. Click **Generate**.
   1. Download the activation request file to your workstation.
   1. Save the file securely. The generated request is valid for 7 days.
1. Process the renewal through IBM:
   1. Transfer the activation request package to the IBM licensing team using the established process.
   1. The IBM licensing team logs in to Citrix Cloud.
   1. Navigate to **Licensing > NetScaler licenses > NetScaler (ADC, SVM)**.
   1. Locate the existing NetScaler instance and select **Renew Activation**.
   1. Select **Enter Manually**.
   1. Extract the required values from `ns_offline_activation_request.json`:
      * `lsid`: NetScaler identifier
      * `pubkey`: NetScaler key
      * `platform`: License type
   1. Enter the values and generate the renewed LAS activation file.
   1. Download the activation file and provide it to the customer.
1. Apply the renewed activation file:
   1. Return to the NetScaler VPX management GUI.
   1. Navigate to **System > Licenses > LAS Offline Activation**.
   1. Select the option to upload the activation file.
   1. Browse to the renewed LAS activation file provided by IBM.
   1. Upload and apply the file.
   1. Confirm that the activation completes successfully.
1. Verify successful renewal:
   1. Connect to the NetScaler CLI.
   1. Execute `show ns laslicense`:

      ```sh
      show ns laslicense
      ```
      {: pre}

   1. Confirm the following:
      * **Status:** `ACTIVE`
      * **Renewalnextdate:** Updated renewal date
      * **DaysToExpiration:** Updated remaining validity period
      * **Licensed capacity:** Expected capacity remains available.
   1. Record the new renewal date and retain the activation information for future reference.

### Important notes
{: #license-renewal-important-notes}

* The offline activation request expires after 7 days.
* The renewed activation file must correspond to the NetScaler instance that generated the request.
* Complete the renewal before the current activation expires.
* IBM's reported activation-validity discrepancy remains under review, so verify the actual next renewal date on the appliance.
