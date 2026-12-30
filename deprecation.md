---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-30"

keywords: fortigate, fsa 10g, firewall, deprecation, end of support, migration

subcollection: fortigate-10g

---

{{site.data.keyword.attribute-definition-list}}

# FortiGate Security Appliance 10 Gbps deprecation on IBM Cloud
{: #deprecation-fortigate}

FortiGate Security Appliance 10 Gbps is deprecated on {{site.data.keyword.cloud}}, with end of marketing on 17 December 2025 and end of support on 31 December 2026.
{: shortdesc}

You must migrate from your FortiGate Security Appliance (FSA) 10 Gbps hardware firewall on {{site.data.keyword.cloud}} before 31 December 2026. If you already migrated your firewall, no action is required.

As previously communicated, the FortiGate Security Appliance 10 Gbps reached end of marketing on 17 December 2025 and reaches end of support (EOS) on 31 December 2026. After the EOS date, IBM decommissions these legacy firewall devices.

After 31 December 2026, IBM doesn't provide support, management, or maintenance for these devices. This announcement aligns with the Fortinet hardware end-of-life milestone. For environments with active workloads behind these firewall devices, inbound and outbound network connectivity might be interrupted, which can cause service disruption.

## Important dates
{: #deprecation-timeline}

| Stage | Date | Description |
| ---------------- | ----------------- | -------------------------------------------------- |
| Deprecation announcement | 17 December 2025 | Announcement of the FortiGate Security Appliance 10 Gbps deprecation. Existing instances continue to run. |
| End of marketing | 17 December 2025 | No new instances of FortiGate Security Appliance 10 Gbps can be created or purchased. Existing instances continue to run. |
| End of support | 31 December 2026 | Hardware support, management, maintenance, and updates end. IBM decommissions devices thereafter. |
{: caption="Deprecation timeline for FortiGate Security Appliance 10 Gbps" caption-side="bottom"}

## Customer impact
{: #customer-impact}

After 31 December 2026 (EOS), the following impacts apply if you have not migrated:

* **IBM Cloud portal functions:** You can no longer use {{site.data.keyword.cloud_notm}} portal functions to add, delete, or modify VLANs and subnets associated with the FSA platform.
* **Appliance management:** You retain the ability to manage firewall objects and security policies directly on the appliance.
* **Unified Threat Management (UTM) updates:** UTM updates, including IPS signatures and FortiGuard URL filtering, are no longer available. If you use URL filtering, you must review your web filter profiles before 1 January 2027 because loss of entitlement might cause traffic to be unexpectedly allowed or blocked.
* **SNMP:** SNMP is no longer available.

## Migration options
{: #migration-options-fortigate-10g}

If you have not migrated your FortiGate Security Appliance (FSA 10G), you must migrate to one of the following supported options:

* **FortiGate-VM for IBM Cloud VPC (Recommended):** Deploy a pay-as-you-go firewall on VPC infrastructure. For more information, see [Getting started with FortiGate-VM for IBM Cloud VPC](/docs/licensed-firewall?topic=licensed-firewall-getting-started).
    * Available licenses: Advanced Threat Protection (ATP), Unified Threat Management (UTM), and Enterprise. To evaluate options, see [Compare license options](/docs/licensed-firewall?topic=licensed-firewall-about-firewall-license-plans-and-instance-profiles).
* **Fortinet Virtual FortiGate Security Appliance (vFSA, Classic infrastructure):** Deploy a virtual firewall on Classic infrastructure. For more information, see the [Migrate from FSA 10G to vFSA tutorial](/docs/vfsa?topic=vfsa-fsa-to-vfsa-migration) and [Getting started with vFSA](/docs/vfsa?topic=vfsa-getting-started-vfsa).
    * Available licenses: Advanced Threat Protection (ATP), Unified Threat Management (UTM), and Enterprise. To evaluate options, see [Compare license options](/docs/vfsa?topic=vfsa-getting-started-vfsa#choosing-vfsa-license).
* **Virtual Router Appliance (VRA 5600):** Deploy an enterprise gateway router with firewall capabilities. For more information, see [Getting started with Virtual Router Appliance](/docs/virtual-router-appliance?topic=virtual-router-appliance-getting-started-vra).
* **Juniper vSRX with the Content Security Bundle:** Deploy a virtual firewall for perimeter security. For more information, see [Getting started with Juniper vSRX](/docs/vsrx?topic=vsrx-getting-started-vsrx).

### Policy migration with FortiConverter
{: #forticonverter-service}

For migrations from FSA 10G to Fortinet-based virtual solutions, the FortiConverter service (included with the Enterprise license plan) can assist with migrating your firewall policies:

* [Access the FortiConverter service](https://service.forticonverter.com/){: external}
* [FortiConverter service contract registration instructions](https://docs.fortinet.com/document/forticonverter-service/25.1.0/online-help/688448/forticonverter-service-contract-registration){: external}
* [Submit a FortiConverter service ticket](https://docs.fortinet.com/document/forticonverter-service/25.1.0/online-help/783478/create-forticonverter-service-ticket){: external}

## Migration assistance
{: #migration-assistance}

* **Paid support plan:** If you have a paid support plan, you can [open a support case](/unifiedsupport/supportcenter){: external} to request migration assistance. Although the {{site.data.keyword.cloud_notm}} Support team cannot perform the migration for you, they can provide guidance on the steps and requirements to help ensure a smooth transition.
* **Basic support plan:** If you have a Basic support plan, click **Create case** to report a technical issue specifically for migration assistance:
    1. From the case form, select **FortiGate - Admin VDOM change** from the list.
    2. In the description, identify the firewall and describe any migration issues.
    3. Submit the case for the {{site.data.keyword.cloud_notm}} Support team to review and provide appropriate migration guidance.
