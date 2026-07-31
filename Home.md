# GOOSE & CRANE

Goose and Crane are a pair of Space Engineers Programmable Block scripts that automate inventory management and production. **Goose** sorts items between containers and tops up reactors, gas generators, and weapons. **Crane** is a companion script that drives assembler queues to user-defined quotas. Each script runs on its own PB and they can be used independently or together.

The most stable version of Goose is published to the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3749439973); that is the recommended download for most players. Pre-release builds of both Goose and Crane are on the GitHub [Releases](https://github.com/briansokol/SE-Goose/releases) page if you want cutting-edge versions.

## GOOSE

GOOSE Organizes Objects & Sorts Everything

Inventory management: sorts loose items between cargo containers by category, keeps stock containers stocked to user-defined quotas, and tops up reactors, gas generators, and weapons with the right consumables. Auto-discovers everything on the same construct as the PB; no block group setup required (an optional `blockGroup` key can limit *where* Goose sorts and stocks).

[**Goose User Guide →**](Goose-Setup-and-Configuration)

## CRANE (Future Release)

CRANE Refines & Autocrafts Nearly Everything

Autocrafting: drives every assembler on the Crane PB's construct from a quota dictionary you maintain on an LCD. Crane fills deficits, disassembles surpluses (in Exact mode), and splits the assembler pool when both kinds of work are queued. Auto-discovers assemblers and `[CCraft]`/`[CError]` LCDs on the same construct as the PB (subgrids included; docked grids included when a connector is tagged `[Federate]`); no block group setup required (an optional `blockGroup` key can limit which assemblers and refineries Crane drives). Refinery management is planned for a future release.

[**Crane User Guide →**](Crane-Setup-and-Configuration)
