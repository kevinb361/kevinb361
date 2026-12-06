# Kevin

Linux sysadmin. I build network, homelab and local AI tools for my own setup, and share the ones
that turn out to be useful. Lately I'm working out where local open-weight models are good enough
and where they fall short.

Most of my code is written with AI coding agents (Claude Code and Codex). I decide what gets built
and what ships, and I'm responsible for what I publish. I use a second model for review and test
changes, including on real hardware when appropriate.

## Merged upstream

Fixes and improvements to projects I use, merged by their maintainers.

- [trunk-recorder-pro](https://github.com/TrunkRecorder/trunk-recorder-pro): 19 pull requests.
  DSP speedups measured on x86, Apple Silicon and Raspberry Pi, SoapySDR fixes, web interface
  security and IPv6, and docs.
  ([Merged pull requests](https://github.com/TrunkRecorder/trunk-recorder-pro/pulls?q=is%3Apr+is%3Amerged+author%3Akevinb361))
- [OpenRig](https://github.com/mvschwarz/openrig), which my agents run on: 4 pull requests.
  Event-loop reporting in `/healthz`, `--help` and `--version` for the daemon entry, and docs.
  ([Merged pull requests](https://github.com/mvschwarz/openrig/pulls?q=is%3Apr+is%3Amerged+author%3Akevinb361))
- [community.routeros](https://github.com/ansible-collections/community.routeros): fix interface
  facts when RouterOS pads indices with extra spaces, tested on CHR with 110 interfaces
  ([#485](https://github.com/ansible-collections/community.routeros/pull/485)).
- [club-3090](https://github.com/noonghunna/club-3090): restore power limits after a sweep
  ([#699](https://github.com/noonghunna/club-3090/pull/699)).
- [pi-fabric](https://github.com/fabric-runtime/pi-fabric): opt-in Claude session persistence
  ([#179](https://github.com/fabric-runtime/pi-fabric/pull/179)).
- [bpctl-silicom](https://github.com/ddos-mitigator/bpctl-silicom): an idempotent DKMS install
  ([#1](https://github.com/ddos-mitigator/bpctl-silicom/pull/1)).

Boring foundations, weird experiments at the edges. More at [zylone.org](https://zylone.org/).
