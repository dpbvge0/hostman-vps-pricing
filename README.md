# hostman vps: Real Prices, Hourly Billing Traps, Backups, and Whether It’s Worth Buying

If you want a small cloud server in Europe or the United States with full root access, NVMe storage, and straightforward hourly billing, **hostman vps is worth considering**. Its interface and deployment options make it especially appealing to developers who do not want to spend an evening learning a sprawling cloud console.

The catch is that the advertised price is not necessarily your final bill. Public IPv4 is optional and costs extra, automatic backups are paid extras, and **shutting a server down does not stop billing**. You must delete it to end its hourly charges. There is also no general money-back guarantee on paid VPS fees.

My recommendation is simple: start with the **2 vCPU / 4 GB plan at $10/month** for a typical app, website, or VPN, unless you already know that 2 GB is enough. Use the free trial if you can get one, keep your prepaid balance small, and confirm the total configuration price in the dashboard before clicking create.

Full disclosure: the links below are affiliate links. If you buy through them, I may earn a commission at no extra cost to you. That is also why I would rather talk you out of a bad purchase than leave you dealing with a server you cannot refund.

## All current Hostman VPS presets and prices

Hostman’s official server page currently lists six presets. Prices below are shown per hour and per month, exactly as listed, with hourly billing available.

| Preset: vCPU / RAM / NVMe | Price per hour | Price per month | Purchase |
| --- | ---: | ---: | --- |
| 2 × 3.3 GHz / 2 GB / 60 GB | $0.00956 | $7.00 | [ Buy the 2 GB cloud server](https://hostman.com/r/bs014072) |
| 2 × 3.3 GHz / 4 GB / 80 GB | $0.01366 | $10.00 | [ Buy the 4 GB cloud server](https://hostman.com/r/bs014072) |
| 4 × 3.3 GHz / 8 GB / 160 GB | $0.03005 | $22.00 | [ Buy the 8 GB cloud server](https://hostman.com/r/bs014072) |
| 8 × 3.3 GHz / 16 GB / 320 GB | $0.06557 | $48.00 | [ Buy the 16 GB cloud server](https://hostman.com/r/bs014072) |
| 12 × 3.3 GHz / 24 GB / 480 GB | $0.10383 | $76.00 | [ Buy the 24 GB cloud server](https://hostman.com/r/bs014072) |
| 16 × 3.3 GHz / 32 GB / 640 GB | $0.13934 | $102.00 | [ Buy the 32 GB cloud server](https://hostman.com/r/bs014072) |

A small pricing discrepancy is worth knowing about. Hostman’s cloud-server page headline says servers are available “from $5/month,” while every preset in its current pricing table starts at $7/month. You can define a custom combination of region, vCPU, RAM, and NVMe storage, and the configurator shows hourly and monthly prices before creation. Budget on **$7/month for a preset**, and only treat a lower price as real if your custom configuration displays it.

Public IPv4 is not automatically included in the table’s headline pricing. Hostman describes it as optional and costing extra. That matters because many VPS comparisons silently compare a server with IPv4 against another server without it. Check the final configuration price for the exact CPU, RAM, disk, region, and IP options you selected.

## Which plan should you choose?

### 2 GB RAM: $7/month

This is enough for a lightweight bot, a small VPN, a personal utility, a tiny static site with a modest backend, or an internal tool with very few users.

It is also the right size for a short experiment where the cost of the trial matters more than headroom. Do not choose it just because it is the cheapest row if you plan to run Docker containers, a database, and an application stack together. Two gigabytes disappears quickly once the operating system, container runtime, database cache, and application processes are all resident.

### 4 GB RAM: $10/month

This is the sensible default for a small production app. It gives you twice the memory of the entry plan for another $3, while keeping the same two vCPU count and adding 20 GB of NVMe storage.

Choose it for a typical web application, a modest Docker deployment, a small database-backed service, or a self-hosted tool that you do not want to babysit. CPU-heavy workloads still need attention: doubling memory does not double processing capacity.

[👉 Check the $10/month configuration in the server builder](https://hostman.com/r/bs014072)

### 8 GB RAM: $22/month

Here you get four vCPU cores, which makes this a better jump for workloads constrained by processing rather than memory alone. It is a reasonable fit for a busier application server, multiple containers, a small build workload, or a service that needs more cache.

The monthly price more than doubles compared with the 4 GB plan, so do not buy it merely because “production” sounds serious. If monitoring shows low CPU usage and little memory pressure on 4 GB, paying for 8 GB is unnecessary.

### 16 GB RAM: $48/month

The 16 GB preset provides eight vCPU cores and 320 GB NVMe. It suits larger application stacks, heavier database caching, more substantial container deployments, and workloads that benefit from eight cores.

Before moving up, identify which resource is running out. Resizing is available from the dashboard, and changing CPU or RAM does not change the server’s IP addresses or erase its data.

### 24 GB and 32 GB RAM: $76 and $102/month

These are the largest listed presets, with 12 or 16 vCPU cores and 480 or 640 GB NVMe respectively.

The 32 GB figure refers to RAM, not GPU memory. These prices do not make the presets GPU servers. For AI work, they can be suitable for CPU-only inference, orchestration, data preparation, or services that call an external model API, but they should not be mistaken for a substitute for a GPU machine.

If your application truly needs 24 or 32 GB of RAM, the presets remove the guesswork. If you are buying one “just in case,” start smaller and resize. Resizing reboots the VM, so plan it for a maintenance window. One limitation matters for capacity planning: **NVMe storage can only grow, not shrink**.

## What you get beyond the numbers

The cloud servers include full root access, NVMe storage, and 200 Mbps connectivity. Hostman describes its data centers as Tier III and says every available region has data-center-level DDoS mitigation. An ISO/IEC 27001:2022 certificate is published and can be reviewed for its scope.

The listed cloud regions are:

- Frankfurt, Germany
- Amsterdam, Netherlands
- New York, United States
- San Jose, United States

That footprint is useful if your users are in Western Europe or on either side of the US. It is less compelling if you need an Asian, South American, or Australian presence, or if a specific city outside those four locations is mandatory.

Deployment is one of Hostman’s stronger points. You can start with one of eight operating systems or deploy one of more than 80 Marketplace applications. Marketplace deployments include automatic SSL setup, which is convenient for people who want a working service rather than a blank Linux box.

The dashboard covers routine operations such as resizing, firewall rules, snapshots, and server recovery. You can also connect servers over a free private network and define inbound firewall rules. Private networking is valuable when you separate an application server from a database or another internal service, but remember that firewall behavior depends on the network type; third-party documentation reviews specifically note limitations for some OVN and BGP private-network setups. Check that your rules apply to the network you are actually using.

For a small team that wants VMs, managed databases, Kubernetes, and application deployment in the same account, this consolidation is a real advantage. Hostman also offers S3-compatible storage and managed services such as PostgreSQL and MySQL, so you are not forced to buy a VM just to assemble every surrounding piece yourself.

## Hourly billing: convenient, but not the same as “pay only when running”

This is the most important part of the review.

Hostman bills servers by the hour and deducts usage from a prepaid balance. **A powered-off server still holds resources, and hourly billing continues.** Deleting the server is what stops its charges.

So there are two very different ways to use the service:

- **Short-term project:** Create the server, do the work, and delete it when finished. Also decide what to do with snapshots, backups, or other resources that may have their own billing.
- **Always-on production service:** Leave it running and budget for its normal monthly cost, plus IP and backup extras. Hourly billing mainly helps with provisioning flexibility, not savings from turning the VM off overnight.

Before deleting anything, make sure you have exported the data you need. A snapshot is not a substitute for understanding what will remain billable or what deletion removes.

Payment is made by card or PayPal, with card payments handled through Stripe. The balance model has a few behaviors that can surprise new customers:

1. **Balance runs out:** Billing failure leads to service suspension. You then have seven days to top up; after that, services and data can be deleted permanently.
2. **Automatic top-ups:** With a saved card, Hostman’s billing documentation describes automatic charging seven days before the balance would run out. The amount normally follows your last payment—one month, or a year’s worth if your previous payment covered a year. If you only wanted to prepay once, review the saved-card and automatic-top-up settings rather than assuming they are off.
3. **Failed payments:** Failed automatic charges are retried. Keep an eye on billing emails instead of assuming a failed charge means the service is immediately closed.
4. **Deletion and arrears:** An unpaid account is not a free way to walk away cleanly. Settle or remove resources deliberately, especially if you intend to close the account.

VAT treatment is not clearly explained on the pages reviewed. Hostman’s operating company is VAT-registered in Cyprus, but that alone does not tell you whether the displayed price is the exact amount that will appear on your invoice. EU customers should check the first invoice, and businesses should keep the VAT details with their accounting records.

[👉 Open Hostman and confirm the total price before creating a server](https://hostman.com/r/bs014072)

## Refunds, free trials, and the cheapest safe way to try it

Do not build your purchase decision around getting a refund later.

Hostman’s terms state that paid subscription fees are non-refundable except where required by law. Third-party reviews of its VPS terms likewise report no general money-back window. If you buy the wrong region or resize your way into an oversized configuration, a refund is not the reliable fix.

There are reports of a free trial for new accounts, available on request without entering a card. Since trial availability is not presented as a universal standing offer on the main cloud-server pricing table, treat it as something to request and confirm, not as guaranteed credit waiting in every account.

A sensible trial sequence is:

1. Request the trial before adding a large prepaid balance.
2. Deploy only in the region you would actually use.
3. Test latency, SSH stability, disk performance, and your real application—not just a synthetic benchmark.
4. Check whether the configuration you need is available in that region.
5. Keep important data backed up outside the VPS, and confirm your own exit or deletion process before spending more.

If a trial is not offered to your account, the $7 entry preset limits the cost of a short paid evaluation, but it is still a non-refundable commitment.

## Backups, snapshots, and why your own copy matters

Hostman distinguishes between two tools:

- **Snapshots** can be taken free before a risky change, making them useful as short-term restore points.
- **Automatic backups** are paid recurring backups.

Neither should be treated as your entire disaster-recovery plan. Third-party reviews of Hostman’s documentation report that automatic disk backups are charged by storage used and caution that a deleted server or a major failure can leave dashboard backups unrestorable. Because those details can change, check the current backup documentation and price shown in your dashboard before relying on them.

For anything important, use the 3-2-1 principle in practical terms: keep at least one copy outside Hostman. That can mean scheduled encrypted exports to another storage provider, object storage in a separate account, or a database backup pipeline you control. Test a restore. A backup you have never restored is only a hope with a filename.

This point becomes especially important if you are running a database on the VPS. Hostman’s managed database products may simplify some operational tasks, but their plans do not autoscale according to third-party reviews; you change plans yourself. Choose based on the maintenance you are willing to perform, not on a vague promise of hands-off scaling.

## SLA and support: read the documents, not just the banner

Hostman’s marketing page advertises **99.98% annual availability**, excluding scheduled maintenance, and states that support is available 24/7. It promises live-chat responses within minutes and a first ticket reply within 15 minutes. Support is available through live chat, tickets, and email.

There is a detail here that more polished reviews skip. A recent third-party review of Hostman’s published SLA PDF reports **99.9% for VDS**, with compensation capped at one month of service, while the marketing pages say 99.98%. Those are not identical commitments.

Before putting a revenue-critical service on Hostman, read the SLA document that applies to the exact service and region you are buying. Look for:

- The covered product and measurement period
- Exclusions, including scheduled maintenance
- How availability and an incident are measured
- How you claim service credits
- The maximum compensation
- Whether you receive credit only, or cash

Also distinguish an uptime credit from business compensation. One month of VPS service is not meaningful compensation for lost sales, but it is normal for infrastructure contracts to limit remedies this way. If your application cannot tolerate an outage, use redundant servers or a multi-provider design rather than relying on the SLA percentage.

Support’s published response-time promise looks strong, and many customer comments praise helpful assistance. Other customers report slow, disputed, or unsatisfying handling of outages. Response time and resolution time are different measurements, so judge support by how it behaves during a real incident if you get a trial—not only by the first reply.

## What customers say, including the uncomfortable parts

A Trustpilot profile capture from December showed a **4.6 rating from 75 reviews**. Positive reviews commonly mention ease of use, a clean interface, affordable tools, stable servers, and helpful support. Several users describe running personal VPNs or small projects without much trouble.

There are negative reports too. Some customers describe multi-hour outages, and at least one review alleges days without connectivity. Third-party commentary referencing late-2025 reviews also describes New York downtime, delayed notice, and compensation offered as free service days rather than cash. Individual reviews cannot prove how common a problem is, and a small review sample can move sharply when a few negative reviews arrive.

The fair conclusion is not “Hostman is unreliable” or “the high rating proves it never goes down.” It is this: Hostman has many satisfied small-project and developer customers, but its track record and scale are not those of a hyperscaler. For modest production workloads, that may be an acceptable trade. For a service with strict availability requirements, redundancy is not optional.

## Fair comparison with alternatives

Hostman is not automatically the cheapest or largest option just because it supports hourly billing. Compare the complete monthly bill after IPv4, backups, storage, and bandwidth-related charges, not only the CPU/RAM row.

- **Hetzner** is worth checking if your priority is raw value in its supported locations and you are comfortable with a more infrastructure-first experience. Hetzner may be the better fit for a price-sensitive fleet with straightforward requirements. Hostman’s appeal is its friendlier all-in-one dashboard and its combination of VPS, Marketplace apps, managed services, and app deployment.
- **DigitalOcean or Vultr** are sensible comparisons if geographic choice, documentation breadth, or a larger long-established cloud ecosystem matters more to you. They may offer a location Hostman does not cover. Hostman remains competitive as an alternative when its four listed locations suit you and you prefer its workflow.
- **A smaller local provider** can be better if you need a specific country, local support arrangements, particular payment methods, or bespoke network conditions. Hostman’s card-and-PayPal approach is convenient, but it does not support every local payment method.

Hostman supports prepaid card and PayPal funding, with no documented crypto or bank-transfer funding method in the payment guides reviewed. If you depend on cryptocurrency payments, regional payment systems, or a formal procurement process, verify this before investing time in deployment.

## Who should buy it, and who should skip it

Hostman is a good fit if you are:

- A developer deploying bots, web apps, internal tools, VPNs, or modest SaaS backends
- A small team that wants root access and Docker-friendly infrastructure without a complex console
- Based near or serving users in Frankfurt, Amsterdam, New York, or San Jose
- Willing to manage your own application, security updates, and external backups
- Comfortable with prepaid, non-refundable billing and the need to delete unused servers

Skip it, or at least design redundancy before buying, if you are:

- Looking for a money-back guarantee as protection against buyer’s remorse
- Expecting charges to stop whenever the VPS is powered off
- Running a mission-critical service from a single VPS
- Needing a large number of global regions or guaranteed local presence outside its listed cities
- Depending on a particular payment method, extensive SLA compensation, or enterprise-scale support commitments

## The purchase decision in one minute

For a first Hostman server, choose **2 vCPU / 4 GB RAM / 80 GB NVMe at $10/month** if you expect a normal application stack. Choose **$7/month** only when the workload is genuinely lightweight. Move to **$22/month** when you need both four vCPU cores and 8 GB of memory, rather than treating it as the default “serious” tier.

Then do these five things before paying:

1. Select the closest of the four cloud regions and verify your latency.
2. Add public IPv4 if you need it and confirm the resulting total price.
3. Decide whether you need paid automatic backups, and arrange an independent backup regardless.
4. Review saved-card and automatic-top-up settings; keep only a modest prepaid balance.
5. Save the applicable SLA and refund terms with your project records.

If those conditions match your project, [👉 create your Hostman VPS here](https://hostman.com/r/bs014072). If you cannot get a trial, start with the smallest configuration that can run a meaningful test, and remember that deleting—not merely stopping—the server is what ends its hourly charges.
