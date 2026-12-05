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

## Local AI, build and test

**Local AI.** I run open-weight models at home on two RTX 3090s and an RTX 4090, and I'm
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
  coding.
- [pi-tmux-job](https://github.com/kevinb361/pi-tmux-job): observable tmux jobs for the Pi coding
  agent.

## Merged upstream

- [trunk-recorder-pro](https://github.com/TrunkRecorder/trunk-recorder-pro), 19 merged:
  - **Speed:** AVX2 copies of the hottest DSP loops, chosen at run time
    ([#293](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/293)) and for the
    multi-symbol detector ([#299](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/299));
    one-pass Airspy real-to-IQ conversion, measured on Zen 5, Apple M4 Max and Raspberry Pi 4
    ([#294](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/294)).
  - **Radios:** a SoapySDR zero-read fix for a radio streaming through SoapyRemote
    ([#273](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/273)); a SoapySDR gain tuner
    ([#275](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/275)); P25 modulation counts
    ([#274](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/274)); dropped samples counted
    by kind ([#307](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/307)); source settings
    restored when switching back to a previous kind ([#304](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/304)).
  - **Web interface:** security fixes for the example pages, imports and Host checks
    ([#297](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/297)); IPv6 listening
    ([#298](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/298)); finding calls by radio
    and signal ([#303](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/303)); gzipped,
    cacheable dashboard files ([#311](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/311));
    clearer source labels ([#276](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/276)).
  - **Docs:** a radio on another machine through SoapyRemote
    ([#295](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/295)), keeping the web
    interface off the internet ([#314](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/314)),
    Raspberry Pi memory and SD-card settings
    ([#312](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/312),
    [#313](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/313)), clock fixes
    ([#309](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/309)) and an agent guide
    ([#308](https://github.com/TrunkRecorder/trunk-recorder-pro/pull/308)).
  - [All my trunk-recorder-pro PRs](https://github.com/TrunkRecorder/trunk-recorder-pro/pulls?q=is%3Apr+author%3Akevinb361).
- [club-3090](https://github.com/noonghunna/club-3090): restore pre-sweep power limits after a
  sweep ([#699](https://github.com/noonghunna/club-3090/pull/699)).
- [pi-fabric](https://github.com/fabric-runtime/pi-fabric): opt-in Claude session persistence
  ([#179](https://github.com/fabric-runtime/pi-fabric/pull/179)).
- [bpctl-silicom](https://github.com/ddos-mitigator/bpctl-silicom): make the DKMS source install
  idempotent ([#1](https://github.com/ddos-mitigator/bpctl-silicom/pull/1)).

- [OpenRig](https://github.com/mvschwarz/openrig), the platform my agent team runs on, 4 merged:
  - the daemon entry answers `--help` and `--version` instead of starting a daemon
    ([#4338](https://github.com/mvschwarz/openrig/pull/4338));
  - the handover skill says what a handover returns to pending
    ([#4339](https://github.com/mvschwarz/openrig/pull/4339));
  - the `/healthz` field table says what the event-loop figures cover
    ([#4402](https://github.com/mvschwarz/openrig/pull/4402));
  - `/healthz` reports a recent window for its event-loop figures, not only since-start
    totals ([#4468](https://github.com/mvschwarz/openrig/pull/4468), from my issue
    [#4342](https://github.com/mvschwarz/openrig/issues/4342)).

  I also report OpenRig bugs with reproductions; the handover bug in
  [#4340](https://github.com/mvschwarz/openrig/issues/4340) is fixed upstream.
  [All my OpenRig pull requests](https://github.com/mvschwarz/openrig/pulls?q=is%3Apr+author%3Akevinb361).

## How I build

I prefer boring foundations and weird experiments at the edges.

Strong defaults over infinite knobs. Live evidence over assumptions. Useful and
inspectable over clever and opaque.

[zylone.org](https://zylone.org/)
