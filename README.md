# Kevin

Linux sysadmin. I build network, homelab, and local AI tools, mostly to run my own setup
and then clean them up enough to share.

I orchestrate a team of AI coding agents (Claude Code and Codex) to do the building. I set the
direction, decide what ships, and I'm responsible for what I publish.

## How the team works

The agents run as a standing team on [OpenRig](https://github.com/mvschwarz/openrig):

- **An advisor** turns what I want into plans, handles the routine calls, and brings me the real
  decisions.
- **An operator** keeps the team running and the work moving.
- **Work lanes** pair a builder with a reviewer from a different model, so the code is checked by
  something other than what wrote it.

My recent pull requests say when they were written with AI assistance, and the older ones were
built the same way.

**Local AI.** I also run open-weight models at home on two RTX 3090s and an RTX 4090, and I'm
working out where local models are good enough and where they fall short, task by task. They also
run my self-hosted assistant and speech tools.

**Build and test.** Changes are checked with sandboxed tests, clean build environments and
measurements on real hardware: x86, Apple Silicon and Raspberry Pi, depending on the project.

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

**Local AI and agent tooling**

- [vllm-tune](https://github.com/kevinb361/vllm-tune) turns local vLLM tuning into reproducible
  benchmark evidence.
- [saga](https://github.com/kevinb361/saga): a lean files-of-record toolbox for AI-assisted
  operations and coding.
- [pi-tmux-job](https://github.com/kevinb361/pi-tmux-job): observable tmux jobs for the Pi coding
  agent.

## Merged upstream

- [trunk-recorder-pro](https://github.com/TrunkRecorder/trunk-recorder-pro): AVX2 copies of the
  hottest DSP loops ([#293](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/293));
  one-pass Airspy real-to-IQ conversion, using a group size per code path and measured on Zen 5,
  Apple M4 Max and Raspberry Pi 4 ([#294](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/294));
  handling a SoapySDR read of 0 ([#273](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/273));
  P25 modulation counts ([#274](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/274));
  a SoapySDR gain tuner ([#275](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/275));
  dashboard source labels ([#276](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/276));
  and docs for a radio on another machine through SoapyRemote
  ([#295](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/295)).
  [All my trunk-recorder-pro PRs](https://github.com/TrunkRecorder/trunk-recorder-pro/pulls?q=is%3Apr+author%3Akevinb361),
  including open ones.
- [club-3090](https://github.com/noonghunna/club-3090): restore pre-sweep power limits after a
  sweep ([#699](https://github.com/noonghunna/club-3090/pull/699)).
- [pi-fabric](https://github.com/fabric-runtime/pi-fabric): opt-in Claude session persistence
  ([#179](https://github.com/fabric-runtime/pi-fabric/pull/179)).
- [bpctl-silicom](https://github.com/ddos-mitigator/bpctl-silicom): make the DKMS source install
  idempotent ([#1](https://github.com/ddos-mitigator/bpctl-silicom/pull/1)).

## How I build

I prefer boring foundations and weird experiments at the edges.

Strong defaults over infinite knobs. Live evidence over assumptions. Useful and
inspectable over clever and opaque.

[zylone.org](https://zylone.org/)
