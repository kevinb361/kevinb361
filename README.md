# Kevin

Linux sysadmin. I build network, homelab, and local AI tools, mostly to run my own setup
and then clean them up enough to share.

## Selected work

**Networking**

- [routeros-inspector-mcp](https://github.com/kevinb361/routeros-inspector-mcp): a read-only MCP
  server for MikroTik RouterOS inventory and policy-backed audits. It is fixture-first, and live
  access is opt-in and fail-closed.
- [netbox-automation](https://github.com/kevinb361/netbox-automation) discovers hosts from MikroTik
  DHCP, Proxmox and ARP scans, correlates them by MAC, and syncs them into NetBox and DNS.
- [netbox-scribe](https://github.com/kevinb361/netbox-scribe) exports NetBox into deterministic
  YAML and Markdown for Git review, RAG and agents. No live credentials are needed downstream.
  Pre-alpha.
- [cake-autorate-tools](https://github.com/kevinb361/cake-autorate-tools): companion tools for
  [cake-autorate](https://github.com/lynxthecat/cake-autorate). They cover a Prometheus exporter,
  a state bridge, a Silicom bypass watchdog and RRUL bufferbloat measurement.
- [wanctl](https://github.com/kevinb361/wanctl) *(archived)* was an adaptive CAKE controller for
  RouterOS and a Linux bridge. Its README records what was learned and why it was retired.

**Radio**

- [sdr-aim](https://github.com/kevinb361/sdr-aim): a terminal tool for aiming an antenna and
  setting SDR gain on trunked-radio control channels. It shows a live per-site meter and runs a
  gain sweep scored on the weakest site. Hardware-tested on an Airspy R2; other radios go
  through SoapySDR.
- Merged upstream fixes for [trunk-recorder-pro](https://github.com/TrunkRecorder/trunk-recorder-pro):
  SoapySDR read handling ([#273](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/273)),
  P25 modulation labels ([#274](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/274)),
  SoapySDR gain tuning ([#275](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/275)) and
  dashboard source labels ([#276](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/276)).
  [All my trunk-recorder-pro PRs](https://github.com/TrunkRecorder/trunk-recorder-pro/pulls?q=is%3Apr+author%3Akevinb361),
  including the open ones.

**Local AI and agent tooling**

- [vllm-tune](https://github.com/kevinb361/vllm-tune) turns local vLLM tuning into reproducible
  benchmark evidence.
- [saga](https://github.com/kevinb361/saga): a lean files-of-record toolbox for AI-assisted
  operations and coding.
- [pi-tmux-job](https://github.com/kevinb361/pi-tmux-job): observable tmux jobs for the Pi coding
  agent.

## How I build

I prefer boring foundations and weird experiments at the edges.

Strong defaults over infinite knobs. Live evidence over assumptions. Useful and
inspectable over clever and opaque.

[zylone.org](https://zylone.org/)
