# SE-Goose

Goose is a Space Engineers Programmable Block script for inventory management. It sorts loose items between cargo containers by category, keeps stock containers stocked to user-defined quotas, and tops up reactors, gas generators, and weapons with the right consumables. It auto-discovers everything on the same construct as the PB — no block group setup required.

> Scope note: Goose handles sorting and balancing only. Production-side automation (assembler queues / autocrafting) lives in a separate, future script.

## User Guide

- [Setup and Configuration](Setup-and-Configuration) — install, opt-out tags, the `[Goose]` CustomData section, PB commands.
- [Sorting and Categories](Sorting-and-Categories) — category tags, priority, classification rules.
- [Stock Containers](Stock-Containers) — `[Stock]` tag, quotas, modes, and the catalog hint system.
- [Name-Tag Quota Overrides](Name-Tag-Quota-Overrides) — set quotas directly in a container's name.
- [Consumer Balancing](Consumer-Balancing) — auto-fill reactors, gas generators, and weapons.
- [Status and Debugging](Status-and-Debugging) — read the Echo display and diagnose problems.

## Design Docs

- [Technical Architecture Design](Technical-Architecture-Design)
- [Inventory Sorter ‐ Functional Design](Inventory-Sorter-%E2%80%90-Functional-Design) (V1)
