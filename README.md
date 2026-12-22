# Cisco Catalyst Center Management Pack for SCOM

**BP IT Cisco Catalyst Center Management Pack** brings Cisco Catalyst Center (formerly Cisco DNA Center) and your campus network into System Center Operations Manager (SCOM): Catalyst Center itself, its sites and all the switches, access points, wireless controllers and routers it manages, with their health, P1 issues and performance data, from one Windows server, without agents and without touching the network devices.

*Supplier: [BP IT Consulting](https://www.bpitconsulting.be/en/). Status: test phase.*

**Product page:** [www.bpitconsulting.be/en/cisco-catalyst-scom-management-pack/](https://www.bpitconsulting.be/en/cisco-catalyst-scom-management-pack/)

## Download

| | |
|---|---|
| **Latest release** (management packs and documentation) | [BPIT.CiscoDNA.zip](https://github.com/BPITConsulting/cisco-catalyst-scom/releases/latest/download/BPIT.CiscoDNA.zip) |
| Release notes and earlier versions | [Releases](https://github.com/BPITConsulting/cisco-catalyst-scom/releases) |
| **Trial license, price quote or question** | [Contact form](https://forms.cloud.microsoft/e/UwtXutZXkr) |
| Prices, early adopter offer and installation package | [Pricing](#pricing) |
| Product page on the website | [bpitconsulting.be](https://www.bpitconsulting.be/en/cisco-catalyst-scom-management-pack/) |

These links always point to the newest version.

## Documentation

| Document | Content |
|---|---|
| [Overview of the management pack](https://github.com/BPITConsulting/cisco-catalyst-scom/releases/latest/download/BPIT-CatalystCenter-Overview-EN.pdf) | what it discovers and monitors, how it works |
| [Installation and licensing guide](https://github.com/BPITConsulting/cisco-catalyst-scom/releases/latest/download/BPIT-CatalystCenter-Installation-Guide-EN.pdf) | step by step, from import to license |

The same documents are in the zip file.

## What it does

* **Inventory:** Catalyst Center, its sites (buildings) and **all network devices** it manages, as switches, access points, wireless controllers, routers, firewalls and other devices, in SCOM views and diagrams. Built for large networks: the inventory is read in parts, tested with more than 1,000 devices.
* **Health:** 15 monitors, including:
  * Catalyst Center: API availability, system health of the appliance (hardware, services, certificates, backup), CPU and memory, certificate expiry;
  * from the watcher node: connectivity and API response time, separate from logon and API problems;
  * network devices: reachability, active **P1 issues**, the Assurance **health score**, and devices that Catalyst Center cannot synchronize, with the reason;
  * sites: the worst state of their devices.
* **Alerts with context:** a P1 alert lists the issues of the device (for example *Interface TenGigabitEthernet1/1/1 is down*) and closes when Catalyst Center closes them. Every alert name starts with *Catalyst Center*, for easy filtering in dashboards and notifications.
* **Performance data:** 26 counters for reports and dashboards (for example SquaredUp): network and client health, clients, device health scores, CPU and memory, healthy devices per site, API response times.
* **Configuration from the SCOM console:** tasks to add, show, test and remove Catalyst Centers on a watcher node, and to install the license. Several Catalyst Centers per watcher node.
* **Light and read-only:** one logon and about a dozen REST API calls per Catalyst Center every 5 minutes, shared by all monitors and rules. A read-only account (Observer role) is enough. Nothing is installed on Catalyst Center or on the network devices, and nothing is changed.

## Screenshots

*These are mockups with illustrative data from a fictional environment. They show what the management pack adds to the SCOM console, and what a dashboard on its health states and performance data can look like, for example in SquaredUp. Click an image to see it full size.*

### Dashboard: Catalyst Center overview

Health of every object type, network and client health, the Catalyst Center appliance, the sites with the fewest healthy devices, the devices with the lowest health score, unreachable devices and P1 issues, and the active alerts.

![Dashboard mockup: Catalyst Center overview](images/dashboard-catalyst-center-overview.png)

### Dashboard: one site

The devices of a building, its healthy devices and clients over 24 hours, the health score of its switches, the access points with the most clients, and its alerts.

![Dashboard mockup: one site](images/dashboard-site.png)

### SCOM console: active alerts

Every alert name starts with *Catalyst Center*. The description says what is wrong: here, the P1 issues Catalyst Center reports for a distribution switch, and the site it is in.

![SCOM console mockup: active alerts](images/scom-active-alerts.png)

### SCOM console: switches

The state of every switch, with its management IP address, site, platform, role and software version.

![SCOM console mockup: switches](images/scom-switches.png)

## Requirements

| Component | Requirement |
|---|---|
| Catalyst Center | Cisco Catalyst Center 2.3.7 (tested with 2.3.7.11) |
| SCOM | SCOM 2019, 2022 or 2025 |
| Watcher node | Windows Server with a SCOM agent and Windows PowerShell 5.1 |
| Network | HTTPS (TCP 443) from the watcher node to Catalyst Center |
| Service account | a Catalyst Center account with the read-only role OBSERVER-ROLE |

## Getting started

1. Download [BPIT.CiscoDNA.zip](https://github.com/BPITConsulting/cisco-catalyst-scom/releases/latest/download/BPIT.CiscoDNA.zip) and import the management packs in SCOM: Library, Discovery, Monitoring, Visualization.
2. Register your Catalyst Center on the watcher node with the console task *Catalyst Center: configure on this server*, and create the Run As account (installation guide §6 and §7).
3. Request a **30-day trial license** with the [contact form](https://forms.cloud.microsoft/e/UwtXutZXkr), with the id of the site Global of your Catalyst Center: the alert of the license monitor shows it (installation guide §8 and §9).
4. Install the license with the console task *Catalyst Center: install license* (installation guide §10). The first health states appear within minutes.

## License

The management pack needs a license per Catalyst Center, issued by BP IT Consulting. Without a license it discovers and monitors nothing for that Catalyst Center: only the monitor *BP IT License* is active, and its alert shows the id of the site Global you need to request the license. That id stays the same through upgrades, hardware replacement and a restore from backup.

* **Trial:** 30 days, with full functionality.
* **After the trial:** a yearly subscription or a perpetual license (see *Pricing*). Converting needs no new import: you receive a new license line.
* **Local check:** the license is checked on the watcher node. The management pack does not contact BP IT Consulting or the internet, and sends no data outside your network.

## Pricing

### License

One license per Catalyst Center, as a yearly subscription. The tier follows the number of network devices managed by that Catalyst Center: switches, access points, wireless controllers, routers, firewalls and other devices.

| Tier | Network devices in the Catalyst Center | Price per Catalyst Center per year |
|---|---|---|
| Small | up to 250 | € 2,400 |
| Medium | up to 1,500 | € 4,800 |
| Large | unlimited | € 9,600 |

Included: all new versions released during the subscription, and support by e-mail (best effort, answer within 2 business days).

### More than one Catalyst Center

The Catalyst Center with the highest tier pays the full price. Every other Catalyst Center of the same customer gets a discount on its own tier:

| Catalyst Center | Discount on its tier |
|---|---|
| Additional production Catalyst Center | 25 % |
| Disaster recovery or standby Catalyst Center (mostly passive, no more devices than the Catalyst Center it protects) | 50 % |
| Lab or test Catalyst Center (up to 50 devices, not used for production) | free |

These discounts do not combine with each other, nor with the early adopter offer.

### Perpetual license

Instead of the yearly subscription, you can buy a perpetual license per Catalyst Center, paid once: 2.5 times the yearly price of that Catalyst Center, after the discounts above.

| Tier | Perpetual license, once | Maintenance per year, from the second year |
|---|---|---|
| Small | € 6,000 | € 1,200 |
| Medium | € 12,000 | € 2,400 |
| Large | € 24,000 | € 4,800 |

* **First year:** new versions and support by e-mail are included.
* **Maintenance** from the second year: 20 % of the license price per year, for new versions and support by e-mail. It is optional: without maintenance the license keeps working, with the last version you received.
* **Early adopter offer:** the same amount as with a subscription, 50 % of one year's subscription of the full-price Catalyst Center, is deducted from the perpetual license.

### Early adopter offer

The management pack is in its test phase. The **first 5 customers get 50 % off the first year** of the license of their full-price Catalyst Center (the one with the highest tier), in return for:

* feedback on what works and what is missing;
* permission to mention them as an (anonymous) reference.

### Installation package: € 899

A fixed-price, remote installation by BP IT Consulting, for one SCOM management group and up to two Catalyst Centers:

* check of the requirements: Catalyst Center service account, certificate, network access;
* setup of the watcher node and registration of your Catalyst Centers;
* import of the management packs, Run As account and license;
* check of the inventory, health states, alerts and performance data;
* a handover session, and a follow-up call after one week to tune thresholds and noisy monitors.

All prices are in euro, excluding VAT. To order, request a quote or ask about larger environments, use the **[contact form](https://forms.cloud.microsoft/e/UwtXutZXkr)**.

## Contact

To request a trial license or a price quote, or to ask a question, use the **[contact form](https://forms.cloud.microsoft/e/UwtXutZXkr)**. BP IT Consulting answers by e-mail.

More about the management pack and the other services of BP IT Consulting, such as the [VMware vSphere Management Pack for SCOM](https://github.com/BPITConsulting/vmware-scom): [www.bpitconsulting.be](https://www.bpitconsulting.be/en/cisco-catalyst-scom-management-pack/).

---

This repository holds the releases and documentation only; the source code is not public.

*Cisco, Cisco Catalyst Center and Cisco DNA Center are trademarks of Cisco Systems, Inc. This management pack is developed by BP IT Consulting and is not affiliated with or endorsed by Cisco.*
