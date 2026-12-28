# CIDR and Subnets Explained: A Cheat Sheet for Network Planning

## What CIDR means

CIDR writes an address with a prefix length, such as /24. The number tells how many bits identify the network.

A larger prefix means a smaller network.

## Count the addresses

A /24 network has 256 addresses, of which 254 are usually usable for hosts. Two addresses are reserved for the network and broadcast.

Use a subnet calculator to check plans. [SoftwareSolutions.net](https://softwaresolutions.net/) has a free CIDR calculator for checking a range before you use it.

## Plan without overlap

Give each network a separate range that does not overlap with others. Write the plan down before configuring devices.

Leave room for growth.

## A worked example

An office plans a /24 network for staff devices and a /27 for printers. Each range is written down before devices are configured, so no addresses overlap.

## Common mistakes to avoid

Confusing prefix length with the number of hosts, and overlapping ranges, cause outages. Do not reuse ranges across sites without a plan.

## Final thoughts

Understanding CIDR makes network planning clearer and avoids conflicts.
