# Gemma open items

Last reviewed against [the inventory](inventory/inventory.yaml) on 2027-01-01.
Check off tasks as you go. Record confirmed facts in YAML and link evidence
there. Leave unresolved values unknown. A passing validation checks structure
and references, so it can still leave open questions.

## Next site visit

- [ ] Photograph both faces of patch-panel-001 and each wall outlet. Record labels, jack positions and unused ports.
- [ ] Trace each run from switch or device through both coupler faces and wall jacks. Record cable IDs and any direct outlet-to-outlet patches.
- [ ] Measure proposed replacement routes and note reusable cords before deciding whether to bypass the panel.

- [ ] Photograph both ends of the fiber and both switch panels before moving cables. Capture port numbers and cable labels.
- [ ] Map switch-001 ports for connections 002–004 and 010. Confirm the router's ether1 and ether5 links and account for other occupied ports.
- [ ] Map switch-002 ports for connection-010 and connections 011–016 and 018. Replace unknown endpoint interfaces with confirmed IDs.
- [ ] Photograph device labels and installed positions, starting with ap-003. Follow the [photo convention](README.md#asset-photos) and check each file opens. Avoid passwords and setup codes.
- [ ] Confirm switch-001 PoE output capability and which ports supply power.

## Maintenance

- [ ] Record router-001's installed RouterOS and RouterBOARD firmware versions separately. Check supported upgrades and prepare a private backup and recovery plan outside Git.
- [ ] Schedule the router software and firmware updates. Verify connectivity afterward and record the resulting versions and date.
- [ ] Investigate the noisy fan noted on switch-002 and record the outcome.

## Resolve inventory questions

- [ ] Confirm VLAN 3 tagging on both sides of the fiber and on the router uplink. Update the hypothesis on connection-010.
- [ ] Confirm address assignment methods for router-001 vlan-2 and vlan-3, ap-001 and mount-001.
- [ ] Identify the model of ap-003.
- [ ] Confirm whether nvr-001 has no hostname configured and document its camera-side interface address and prefix.
- [ ] Confirm camera-001 MAC, address assignment and subnet mask. Trace its physical cable and PoE source separately from logical connection-017.

## Add remaining equipment

Check existing records first, particularly ap-001 through ap-003 and boost-001.

- [ ] Remaining eero units and their backhaul connections
- [ ] Remaining Sonos equipment
- [ ] Alarm.com equipment
- [ ] Thermostats
- [ ] Roku devices
- [ ] Peloton equipment
- [ ] PowerView shades and any associated controllers

## First power inventory

- [ ] Pick one power supply. Record its location and label information, then trace its input source and the load it feeds.
- [ ] Map pdu-001 outlets to their loads and identify its upstream supply.
- [ ] Add batteries, inverter and charge controller as confirmed. Record physical connections separately from operational requirements.
- [ ] Validate after each batch with the [README commands](README.md).

## Observatory power follow-up

- [ ] Photograph the disconnected inlet and visible markings. Confirm connector designation and ratings.
- [ ] Record the pier supply location and nameplate. Confirm which receptacle it uses and which halves the switch controls.
- [ ] Survey remaining duplex outlets and identify those with two USB-A charging ports.
- [ ] Establish generator-mode power paths from documentation or qualified review.
- [ ] Review the [stationary charging and backup idea](scenarios/rotating-dome-ac.md) separately from current wiring.
- [ ] Photograph inverter controls and model label. Current practice is to turn all switches on. Check the matching manual for each switch's purpose and required positions by operating mode, including generator operation. Keep unconfirmed settings unknown.
- [ ] Record emergency-stop-001 location and supporting documentation. When modeling dome and hatch operations, capture the shared stop condition separately from device failures.
