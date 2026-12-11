---
copyright:
  years: 2017, 2026
lastupdated: "2026-12-11"

keywords: renewal, license, citrix, vpx, las

subcollection: citrix-netscaler-vpx

---

{{site.data.keyword.attribute-definition-list}}

# Action required: Renew your NetScaler VPX license
{: #license-renewal}

Annual renewal of NetScaler VPX licenses is now required to maintain license compliance and ensure uninterrupted service. Customers can begin renewing their licenses starting **7 December 2026**.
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

1. Log in to the NetScaler ADC GUI.
1. Browse to **System > Licenses > ADC License**.

   If the **License Activation Service (LAS) offline activation** section is displayed, it shows the following information:

   * **Status:** The current state of the license activation.
   * **Last Renewal/Activation:** The date that the current activation file was applied.
   * **Upcoming Renewal:** The date by which you must renew the license.
   * **License Entitlement Expiry:** The number of days remaining on your license entitlement.

1. Before the **Upcoming Renewal** date, click **Renew now** or **LAS Offline Activation**, whichever is displayed on the **ADC License** tab. Both open the screen where you generate an activation request file, which contains unique identity information for the NetScaler instance.
1. In the **Generate NetScaler offline activation request file** section, click **Generate**.
1. After the file is generated, click **Download** to save it to your local system.

   The activation request file expires after 7 days.
   {: important}

1. To request a license activation file for your NetScaler, open the IBM-provided support case titled "VPX Annual License Renewal" and provide the following information:

   * **Subject:** VPX Annual License Renewal
   * VPX instance details, such as your NetScaler IP, version, hostname, and serial if available.
   * Attach the LAS activation request file that you generated.

   Do not open a new support case. Use the case provided by IBM Support only. To view support cases, log in to the [IBM Support site](/unifiedsupport/cases){: external} and click **Cases > View your cases**.
   {: remember}

   IBM Support registers the NetScaler with Citrix, obtains a license activation file, and attaches the activation file to your support case.

   The activation file expires after 1 year.
   {: note}

1. Upload the LAS activation file:

   1. Return to the NetScaler ADC GUI (**System > Licenses > ADC License**, then click **Renew now** or **LAS Offline Activation**).
   1. In the **Upload NetScaler activation file** section, click **Upload File**.
   1. Select the activation file that you received from IBM Support.
   1. Click **Yes** to confirm the activation.
   1. If prompted, click **Reboot** for the license to take effect.

      A reboot is not required in the following scenarios:

      * You have the same perpetual license file (file-based licensing) or Fixed-term Bandwidth license file (file-based licensing) and are switching to the same Fixed-term Bandwidth license entitlement by using LAS.
      * You are an existing LAS user and are performing these steps after renewing your license contract.

This concludes the annual license renewal. To verify license activation, go to **System > Licenses**.
