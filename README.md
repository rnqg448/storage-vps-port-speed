# Storage VPS hosting: what $5 a month actually buys, why the port speed decides whether you can use it, and when block storage beats a big-disk plan

Storage VPS hosting starts around $4 a month for 160GB of HDD with 2TB of monthly transfer, and runs to about €29.60 a month (a 24-month contract rate, tax included) for 1.4TB of SSD on a 1Gbps port. Two different products sit inside that range and get sold under the same name.

The first is one VM with a large local disk, usually spinning HDD with an SSD cache layer in front. The second splits the purchase in two: a small compute instance, plus storage volumes that live on a separate cluster and attach over the internal network. Which model you pick decides your price per gigabyte, your restore time, and what happens when the physical host dies.

FranTech (the company that sells its VPS line as BuyVM) takes the second approach without advertising it. The slices are small, the disk you actually came for is a $1.25 add-on block, and every plan ships with a 1Gbps port that isn't metered. That combination is either exactly what you need or completely wrong, and the difference is usually about two questions: how much data, and how fast you need it back.

## The short version, if you already know your workload

> **Buy the $3.00 slice and bolt on 256GB blocks at $1.25 each.** A 512MB slice plus one block costs $4.25 a month and gives you 256GB of HDD storage, a 10GB NVMe boot disk, one IPv4, a /48 of IPv6 and an unmetered 1Gbps port. Two blocks ($5.50 total with the slice) is 512GB. Four blocks ($8.00) is just over 1TB, which is cheaper than any 1TB single-box plan in this article.
>
> This suits backups, archives, media that gets streamed rather than hammered, and anything where the monthly bill matters more than disk latency. It does not suit a database that needs high IOPS.
>
> 👉 [Check current FranTech slice and block storage pricing](https://my.frantech.ca/aff.php?aff=7343)

## The full FranTech lineup, and where the storage actually comes from

The order page currently lists an 11-plan Miami AMD Ryzen KVM group, all priced in USD per month. Every one of them is a compute plan with a modest NVMe disk attached, from 10GB up to 640GB. None of these is a big-disk storage VPS on its own; the capacity comes from Block Storage, sold separately as 256GB HDD blocks at $1.25 a month each.

| Plan | vCPU / RAM | Included storage | Network | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- | --- |
| 512MB | 1 core / 512MB DDR4 | 10GB NVMe | 1000Mbit unmetered | $3.00 | [Order 512MB](https://my.frantech.ca/aff.php?aff=7343) |
| 1GB | 1 core / 1GB | 20GB NVMe | 1000Mbit unmetered | $5.00 | [Order 1GB](https://my.frantech.ca/aff.php?aff=7343) |
| 2GB | 1 core / 2GB | 40GB NVMe | 1000Mbit unmetered | $10.00 | [Order 2GB](https://my.frantech.ca/aff.php?aff=7343) |
| 4GB | 1 core / 4GB | 80GB NVMe | 1000Mbit unmetered | $20.00 | [Order 4GB](https://my.frantech.ca/aff.php?aff=7343) |
| 8GB | 2 cores / 8GB | 160GB NVMe | 1000Mbit unmetered | $38.00 | [Order 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| 12GB | 3 cores / 12GB | 240GB NVMe | 1000Mbit unmetered | $56.00 | [Order 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| 16GB | 4 cores / 16GB | 320GB NVMe | 1000Mbit unmetered | $75.00 | [Order 16GB](https://my.frantech.ca/aff.php?aff=7343) |
| 20GB | 5 cores / 20GB | 400GB NVMe | 1000Mbit unmetered | $95.00 | [Order 20GB](https://my.frantech.ca/aff.php?aff=7343) |
| 24GB | 6 cores / 24GB | 480GB NVMe | 1000Mbit unmetered | $115.00 | [Order 24GB](https://my.frantech.ca/aff.php?aff=7343) |
| 28GB | 7 cores / 28GB | 560GB NVMe | 1000Mbit unmetered | $130.00 | [Order 28GB](https://my.frantech.ca/aff.php?aff=7343) |
| 32GB | 8 cores / 32GB | 640GB NVMe | 1000Mbit unmetered | $145.00 | [Order 32GB](https://my.frantech.ca/aff.php?aff=7343) |

Every plan includes one IPv4 address and a /48 IPv6 block. DDoS-filtered IPs are listed as an option from the 1GB plan upward. The 512MB entry plan does not list that option.

Two notes on the prices above, because FranTech's own pages are not perfectly consistent. The order page labels these as "starting from" rates, and the homepage advertises SSD slices from $2.00 a month, with a 1GB / 20GB SSD slice at $3.50. The Miami Ryzen group starts at $3.00 for 512MB instead. These look like different product lines or locations rather than a mistake, so confirm the number on the checkout screen for the location you pick before you commit.

For a storage build, the plan you choose is mostly a decision about CPU, RAM and how many blocks the platform will let you attach. Ask support how many slabs a given slice can hold; that limit, not the price, is what usually stops people.

## What a gigabyte costs once you count what's bundled

The per-gigabyte figure is the fastest way to see which of these products you're actually shopping for, as long as you remember what each number includes.

| Product | What the price covers | Per GB / month | Per TB / month |
| --- | --- | --- | --- |
| FranTech Block Storage Slabs | 256GB HDD block only, attached to a slice bought separately | ~$0.0049 | ~$4.88 |
| Synteq block storage | Storage volume only, compute configured separately | ~$0.004 | $4.00 |
| RamNode storage VPS | HDD, CPU, RAM, IPv4 and metered traffic in one plan | $0.016–$0.025 | $16–$25 |
| Contabo Storage VPS | SSD, CPU, RAM, port and unmetered traffic, 24-month rate incl. tax | €0.0112–€0.0211 | €11.20–€21.10 |

The top two rows and the bottom two rows are not the same purchase. A $4.88-per-TB slab still needs a $3.00 slice to hang off, and a $4.00-per-TB Synteq volume still needs compute; add those back before comparing anything. Once you do, the FranTech route lands at roughly $8.00 a month for a 512MB slice plus 1TB of HDD-backed block storage, against $17 a month for RamNode's 1GB / 1000GB / 10TB plan. The RamNode plan gives you four times the RAM and a 10TB traffic allowance in one box. The FranTech build gives you an unmetered gigabit port and the ability to add another 256GB for $1.25 rather than migrating to a bigger plan.

RamNode's ladder runs from $4 for 160GB through $12 for 650GB, $22 for 1350GB and $64 for 4000GB with 150TB of traffic. Its per-gigabyte rate improves as you climb, from about $0.025 down to $0.016. If you want one machine holding 4TB, that's a reasonable $64. If you want 1TB and a fast port, the slab math wins by a wide margin.

## HDD, SSD, or a volume on someone else's cluster

Pick HDD with an SSD cache if your data is written once and read in sequence: backups, archives, media libraries, log dumps. Pick SSD if the workload is mixed and you want fast random reads at the cost of capacity per dollar. Pick a network volume if you expect to grow and don't want to rebuild the server to do it.

The HDD camp is explicit about it. Nortonhost describes its disks as HDD with "a layer of SSD cache on top" that accelerates frequent reads, and sells 700GB to 3TB of it alongside 10TB to 35TB of monthly traffic. RamNode sells up to 4TB of HDD per VPS and lists Plex, Jellyfin, Nextcloud and seedbox use as the target workloads. Both are priced for capacity, not for IOPS.

Contabo takes the opposite trade. Its Storage VPS line is SSD throughout, from 300GB to 1.4TB, and the product page says it suits "applications that don't have high I/O requirements" that read and write a lot of data, with self-hosted Nextcloud as the headline example. That is a fair description of SSD-backed storage VPS in general: fast enough for a file server, not a substitute for a database volume.

The decoupled model shows up at Synteq, which sells block volumes at $4 per TB per month, attached over the internal network and visible as ordinary disks. Its pitch is that adding space means attaching another volume rather than migrating to a bigger plan. On the resilience question, the company states that if a physical host fails, the VPS restarts on a healthy host with its volumes still attached, and characterises single-box storage VPS as offline until the host is repaired. That comparison comes from a vendor selling the alternative, so treat it as a design description rather than an independent benchmark.

FranTech's slabs are HDD blocks in this same category, with one difference that matters: they are sold as add-ons to a slice rather than as the whole product.

## Port speed decides whether the cheap disk is usable

A backup you can't pull back in reasonable time is not a backup. The bandwidth tiers in this market vary by more than the disk prices do, and the port speed on the plan is what sets your restore time.

RamNode's traffic allowance runs from 2TB a month on the $4 plan to 150TB on the $64 plan. Nortonhost bundles 10TB to 35TB a month on ports from 500Mbps to 1Gbps. Contabo advertises unlimited traffic in both directions on ports from 200Mbit/s to 1Gbit/s, and states in the same breath that a fair usage policy applies and that it "reserves the right to throttle servers with exceptionally high or disruptive usage patterns." OBHost sells 1Gbps unmetered from a Frankfurt data centre. Every FranTech plan above lists a 1000Mbit unmetered port.

Read "unlimited" and "unmetered" as "no per-gigabyte invoice," not "no limits." Contabo publishes the throttle clause; most providers bury the equivalent in an acceptable use policy. If you plan to push tens of terabytes a month, read that document before you buy, because it is the only place the real ceiling is written down.

The practical difference shows up on restore day. Moving 2TB at a sustained 25MB/s, roughly what a 200Mbit port delivers, takes about 23 hours. The same 2TB at 125MB/s on a gigabit port takes about four and a half hours. Neither is instant, and one fits inside a maintenance window.

If your storage VPS is a disaster recovery target, that gap is the whole argument for paying attention to the port rather than the disk size.

👉 [See the FranTech plans with 1Gbps unmetered ports](https://my.frantech.ca/aff.php?aff=7343)

## Billing terms to read before you pay

The advertised monthly figure is often not the monthly figure you'll be charged. Contabo's Storage VPS page shows two prices side by side, and the smaller one is a 24-month contract rate including applicable taxes, not a monthly price. €5.50 becomes €4.40, €14.00 becomes €11.20, €37.00 becomes €29.60, all under the label "for the first 24 months." The renewal price from month 25 is not shown on the page, so ask before you sign.

The same page states the contract terms in plain text: minimum initial contract length of one month, minimum following contract length equal to the initial length, and minimum cancellation notice of none for pre-paid accounts or four weeks for post-paid. Nortonhost offers hourly billing or fixed terms, which suits a temporary migration target far better than a two-year commitment.

Three things to confirm on any storage plan before checkout:

1. What the renewal price is, and when it starts.
2. What the minimum contract length and cancellation notice are.
3. Whether the price shown includes tax and which currency you'll be billed in. OBHost's page, for example, displays euro pricing based on visitor location while a dollar figure appears elsewhere on the same page.

## When a storage VPS is the wrong purchase

Buy object storage instead if your software talks in API calls and per-request pricing, if several people or devices need shared access to the same files, or if you want someone else handling replication and durability. OBHost itself draws this line when describing its own product: unlike S3-style storage, a storage VPS has no per-request fees, no API charges and no throttling, which is exactly why it's worse for those workloads.

Skip it too if you need high IOPS. Spinning disks with a cache layer in front will serve a Nextcloud instance fine and will make a transactional database miserable.

And if you only need a few hundred gigabytes, price the free tiers of mainstream object storage first. A storage VPS starts making sense somewhere around the point where you want a filesystem, root access, and a flat bill.

## FAQ

**What's the difference between a storage VPS and a normal VPS?**
A storage VPS trades CPU and fast local disk for capacity and bandwidth. OBHost defines it as a VPS "optimized for maximum storage capacity rather than compute performance," with large HDD storage and a 1Gbps unmetered port, while a standard VPS prioritises CPU, RAM and NVMe. The line has blurred: Contabo's storage line is SSD, and some providers sell NVMe storage plans, so check the disk type rather than the product name.

**Do I pay again to download my own backups?**
Depends on the pricing model. Metered plans count the restore against your monthly allowance; RamNode's smallest plan includes 2TB a month, which covers a full restore of its 160GB disk many times over. Contabo and OBHost advertise unlimited or unmetered traffic with fair use conditions attached. Synteq prices egress at zero and makes it a selling point. Ask what happens if a restore pushes you past the allowance.

**Is unlimited traffic really unlimited?**
No provider means it literally. Contabo publishes the throttling clause. Others put the same restriction in an acceptable use policy. For backup and media workloads in the low terabytes per month, the practical ceiling rarely matters. For a seedbox pushing tens of terabytes, it does.

**Can I run Nextcloud or Plex on one?**
Yes, and both are listed as intended workloads by the providers selling these plans. Nextcloud is Contabo's lead example and RamNode lists Plex, Jellyfin and Emby directly. Plan the CPU for transcoding: a 1-core plan will store and serve media, but it won't transcode more than one stream.

**How much does 1TB of storage actually cost?**
On a single-box plan, roughly $11 to $25 a month depending on the provider and contract length. On a slab model, about $5 a month for four 256GB blocks, plus the cost of the slice they attach to.

## Picking your configuration

If you're building an offsite backup target for one server, take the smallest slice and one 256GB block. That's $4.25 a month for more space than most single servers use, on a port fast enough to restore it overnight. Adding CPU and RAM you'll never touch is the most common way people overspend on storage.

If you're hosting a media library that gets streamed, the port matters more than the disk. A gigabit unmetered port handles several concurrent streams without thinking about it, and it means a re-sync of the whole library doesn't become a week-long project. FranTech's slabs, RamNode's high-bandwidth tiers and OBHost's unmetered gigabit all fit here; check the traffic clause on each.

If you expect the collection to keep growing and you don't want to migrate servers every year, buy something that lets you attach capacity instead of replacing the machine. That's the slab model at FranTech, the volume model at Synteq, and the plan-upgrade path at everyone else.

Before you pay, confirm three numbers on the checkout page: the billing period the price refers to, the renewal rate, and whether tax is included. Then check that the plan allows as many storage blocks as you plan to attach.

👉 [Start with a FranTech slice and add 256GB blocks as you need them](https://my.frantech.ca/aff.php?aff=7343)
