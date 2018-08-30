# New UI Proposal

[Firewalld](https://firewalld.org) replaced SuSEFirewall2 as the default firewall solution in
openSUSE Leap 15.0 and SLE 15. Although YaST supports Firewalld under the hood, nowadays there is no
GUI to configure it (the upstream `firewall-config` tool is used instead) so we are on the process
of defining a new one.

The idea behind this document is to show some UI alternatives in order to discuss and select the
best one.

## The Old UI

Let's start by showing some screenshots of the old UI so we can compare it with the proposals.

[[/images/old-ui-allowed-services.png]]

## Proposals

In firewalld, zones are a core concept. There is a set of predefined zones but, unlike
SuSEFirewall2, firewalld allows the user to define custom zones. And, like SuSEFirewall2, you can
define a set of allowed services, ports, custom rules, etc. for each zone.

### Proposal #1

The entry point of this proposal are the zones. The menu contains an option
(`Zones`) that will present a list of zones (similar to the devices list in the partitioner).
Every zone will be listed in the menu.

[[/images/proposal-1-zone-view.png]]

When the user clicks on a given `zone`, a set of tabs with the zone related options (*Services*,
*Ports*, etc.) will be presented.

### Proposal #2

In this approach, the entry points are the configuration items (*services*, *ports*, etc.). All
these items are included in the menu and the zones are listed below.

[[/images/proposal-2-overview.png]]

