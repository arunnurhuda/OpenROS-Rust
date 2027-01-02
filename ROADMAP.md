# OpenROS-Rust Roadmap

This document tracks the high-level milestones and planned changes for **OpenROS-Rust** from the current `v0.9.x` security baseline series toward the **`v1.0.0`** production LTS milestone.

---

## `v0.9.x` — Security Baseline & Stabilization (Current Series)

- [x] **Security Baseline (`v0.9.0`)**: Ed25519 signed `.orospkg` packages (`openros-pkgsig` + `openros-verify`), fail-closed initramfs verification, plaintext LAN provisioning gate, full `Policy::Sensitive` redaction (`GHSA-2v52-v4c2-932j`), fail-closed `nftables` with `nft -c`, non-root user-namespace containers, and 80/80 audit remediation.
- [x] **Post-`v0.9.0` Hardening & Parity (`main` / upcoming `v0.9.1`)**:
  - Linux `7.3.11` LTS kernel with pinned SHA-256 verification and automatic one-time post-upgrade kernel reboot & rollback restore.
  - Multi-arch Docker (`amd64` / `arm64`) & hardened Compose defaults.
  - DNS static multi-record & `86400s` default TTL, IPv6 mangle mark actions/matchers, firewall mangle `passthrough=no` & `change-ttl`, modify-only routing filter fallthrough, and distinct VRF routing table ID allocation.
  - Per-source connection limits, pre-login timeouts, streaming REST file uploads, per-router unique HTTPS keys, and IPv6/VLAN/PPPoE WAN drop hardening.
  - **CGNAT PBA Foundation (P0)**: Honest auto-apply & rollback on profile mutation, typed `/ip pool` boot replay fix, strict pool/interface/block-size validation, router-IP exclusion from private pools, explicit overflow drop + counter/log, apply audit logging, and `/ip firewall cgnat-pba` CLI menu.
- [ ] **Remaining `v0.9.x` Stabilization**: Close out pending community PRs, expand automated QEMU smoke tests, and cut stabilized `v0.9.x` maintenance releases.

---

## `v1.0.0` — Production LTS Milestone (Planned)

### 1. Package Tree & System Identity Rename (`routeros` → `openros`)
- [ ] Rename the root base system bundle in `System → Packages` (WinBox 4, WebFig, CLI `/system package`, REST API) and `manifest.env` (`NAME=openros`) from `routeros` to **`openros`** (`openros` → `dhcp`, `ppp`, `routing`, `security`, `snmp`, `system`) so there is no naming overlap with MikroTik RouterOS.
- [ ] Keep a backward-compatible alias for legacy `NAME=routeros` packages (`<= v0.9.x`) so in-place upgrades and downgrades remain seamless.

### 2. Multi-Architecture & Bare-Metal Hardware Support
- [ ] Official pre-built `aarch64` appliance images (ISO, `.qcow2`, signed `.orospkg`) alongside `x86_64`.
- [ ] Expanded hardware compatibility testing across 10G/25G SFP+/SFP28 NICs, 4G/5G WWAN modems, and fanless x86/ARM router boards.

### 3. Routing, CGNAT (DANOS-Model), VPN & Data-Plane Maturity
- [ ] **CGNAT Routed Public Pool & Dynamic PBA (P1–P2, DANOS-inspired)**:
  - Formalize routed public-pool topology (public pool defined only in CGNAT config, routed from border router without binding to uplink interfaces) with graceful address draining & live pool status.
  - Add optional **Dynamic Port Block Allocation** mode alongside Deterministic PBA: on-demand block expansion (`max-blocks-per-subscriber`), paired pooling, idle block release, per-subscriber session quotas & counters, `remove subscriber`, and structured alloc/release logging (syslog / rotating file / IPFIX IE 225–228).
  - Separate `address-group` / `public-pool` / `policy` objects with per-policy RFC 6888 session timeouts and full CLI diagnostics.
- [ ] **Carrier CGNAT Extensions (P3)**: PCP, ALGs, NAT64/DS-Lite/MAP-T, HA failover, and published bare-metal benchmarks (Gbps, Mpps, CPS, concurrent sessions).
- [ ] Full BIRD 3 BGP/OSPF/BFD and FRR MPLS/LDP/VRF operational parity with WinBox 4 and WebFig.
- [ ] Hardware-verified eBPF/XDP FastTrack benchmarks and zero-downtime reload improvements.
- [ ] Modern VPN ecosystem connectors (WireGuard, strongSwan IPsec, OpenVPN, and Tailscale integration).

### 4. Companion Ecosystem Integration
- [ ] Tighter integration with **[OpenROS-Desk](https://github.com/dionipe/OpenROS-Desk)** (pure-Rust desktop management client with MNDP discovery and TLS fingerprint pinning).
- [ ] Public release & native integration of **OpenROS-NDR** (standalone Rust NetFlow v5/v9/IPFIX threat detection, 1-click Firewall SOAR, and BIRD 3 BGP RTBH `/32`).

### 5. Long-Term Support & Continuous Assurance
- [ ] Automated QEMU & container end-to-end regression suite in CI.
- [ ] Continuous CycloneDX SBOM, CVE, and CISA KEV tracking on every release.

---

## Contributing

Want to help shape `v1.0.0`? Open an issue or pull request at https://github.com/dionipe/OpenROS-Rust.
