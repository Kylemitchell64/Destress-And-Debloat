# Wi-Fi and Home Network Speed: Diagnostic Deep Dive

An AI agent prompt for diagnosing and tuning a slow home network end to end, from the radio link up to the ISP. It works through each layer in turn (RF, client OS stack, LAN, router, WAN line, DNS, applications), measures before it changes anything, and makes one reversible change at a time.

| | |
|---|---|
| **Audience** | Comfortable with a terminal, router admin UIs and basic networking (IP, DNS, NAT, TCP). |
| **Needs** | An AI agent that can run shell commands on the affected machine (for example a terminal coding agent). Chat-only assistants can follow it too if you paste command output back. |
| **Platforms** | macOS, Windows, Linux. Any router: ISP gateway, consumer, mesh, OpenWrt, UniFi and similar. |
| **Time** | 45 to 120 minutes, depending on how many fixes you apply. |
| **Changes made** | None until you approve a ranked plan. Privileged commands are handed to you to run yourself. |

## How to use

1. Open the agent on the machine that has the problem, on the Wi-Fi network that has the problem.
2. Copy the whole prompt below and paste it as your first message.
3. Answer the agent's questions in Phase 1. Your answers decide which phases get the most attention.
4. Review the ranked plan in Phase 10 and approve fixes one at a time.

## The prompt

```text
My home network is slower than it should be. Act as a senior network engineer with shell access to this machine: find the bottleneck, prove it with measurements, and help me fix it. I'm technical. Skip the basics, show me the relevant lines of raw output with your interpretation, quantify everything (units, medians, p95, min/max), and say how confident you are in each conclusion. Reply in the language I write to you in.

=== GROUND RULES (apply to the whole session) ===

1. Read-only first. Phases 0 to 9 only observe and measure. Change nothing (OS settings, adapter properties, router config, services) until I have seen the ranked plan in Phase 10 and approved a specific item.
2. One change at a time. Before each change, state: what it changes, the mechanism by which it should help, expected effect size, risk, downtime, and the exact rollback. After each change, re-run the relevant test from the baseline, under the same conditions, and report the delta. If it didn't help, roll it back unless I say otherwise.
3. No secrets in chat. Never ask me to type or paste a password, PSK, API token, router admin credential or recovery code into this conversation. When a login is needed, open the page or app and let me authenticate myself. Redact MAC addresses and public IPs if I ask you to share output elsewhere.
4. Privileged commands are mine to run. Do not run anything that needs sudo, an elevated PowerShell/cmd, or root. Give me the exact command, explain what it does and how to undo it, and wait for me to paste the result.
5. No installs without approval. Before installing anything (iperf3, mtr, speedtest CLI, nethogs, etc.), say what it is, why the built-in tools aren't enough, how to install it, and how to remove it. Prefer built-in tools and well-known websites.
6. Regulatory domain. Never set the router or adapter to a country other than the one I'm actually in to unlock channels or transmit power. It's illegal in most jurisdictions and DFS channels exist to protect radar. Setting it correctly (for example a Linux adapter stuck on the "00" world domain) is fine and can legitimately unlock channels.
7. Data caps. If my plan has a cap or runs over cellular, warn me before every WAN speed test with an estimate of the data it will use. LAN-only tests (iperf3 to a local host) don't touch the WAN and are preferred when they answer the question.
8. Don't break things I rely on. Never disable 2.4 GHz outright (most smart-home devices need it). Flag any change that could knock IoT devices, cameras, consoles or work VPNs offline.
9. Provider locks. If an ISP-managed setting is locked, say so and move on. Don't look for ways around it.
10. When you need input, ask one short, specific question and wait.
11. If you can write files, ask whether to keep a running log (network-tuning-log.md in the current directory) with the baseline, findings, every change, and its rollback.

=== PHASE 0: RECON (read-only) ===

Build a complete picture of this client and its link. Collect: OS and version, Wi-Fi chipset and driver version, interface name, SSID, BSSID, band, channel, channel width, PHY mode (802.11n/ac/ax/be), MCS index and spatial streams if available, negotiated TX/RX PHY rate, RSSI, noise, SNR, security (WPA3-SAE, WPA2-PSK/AES, mixed/transition, TKIP, WEP, open), PMF status, IPv4/IPv6 addresses, default gateway, DNS resolvers (and whether DoH/DoT is in use), MTU, and any active VPN, proxy, or virtual adapters.

macOS:
- system_profiler SPAirPortDataType (on recent macOS the SSID may be redacted unless the terminal has Location permission; carry on, BSSID/channel are enough)
- ipconfig getsummary en0 (adjust the interface name)
- route -n get default ; scutil --dns ; scutil --nc list ; networksetup -listallhardwareports
- ifconfig en0 | grep -E 'mtu|media|status'
- Offer, for me to run: sudo wdutil info (MCS, NSS, CCA/channel utilization, noise, tx rate). The old "airport" utility is gone on current macOS, so don't use it.

Windows (PowerShell, non-elevated unless noted):
- netsh wlan show interfaces ; netsh wlan show drivers
- Get-NetAdapter | Format-Table Name,InterfaceDescription,Status,LinkSpeed,DriverVersion,DriverDate
- Get-NetAdapterAdvancedProperty -Name "Wi-Fi" | Format-Table DisplayName,DisplayValue
- ipconfig /all ; Get-DnsClientServerAddress ; Get-VpnConnection
- netsh interface ipv4 show subinterfaces (MTU)
- Windows reports signal as a percentage. Convert with dBm ≈ (percent / 2) − 100 and say it's approximate.
- Offer, for me to run elevated: netsh wlan show wlanreport (HTML report of disconnects, roams and failures over the last 3 days).

Linux:
- iw dev ; iw dev <if> link ; iw dev <if> info ; iw dev <if> station dump (tx bitrate with MCS/NSS, signal avg, tx retries, tx failed, beacon loss)
- iw dev <if> get power_save ; iw reg get
- nmcli -f GENERAL,WIFI-PROPERTIES,IP4,IP6 dev show <if>
- ethtool -i <if> (driver and firmware) ; ip -br addr ; ip route ; ip -6 route ; resolvectl status
- iw dev <if> survey dump (channel active/busy time, if the driver supports it)

Interpret:
- RSSI: -30 to -60 dBm strong; -60 to -67 good for most uses; -67 to -75 marginal for real-time traffic; below -75 poor.
- SNR: ≥ 40 dB excellent, 25 to 40 good, 15 to 25 marginal, < 15 bad.
- Compare the negotiated PHY rate against what this client and AP should achieve for the band, width and spatial streams (for example 2x2 Wi-Fi 6 at 80 MHz tops out at 1201 Mbps PHY). Real TCP goodput is typically 50 to 70% of PHY rate. A low MCS at strong RSSI points to interference, not distance.
- Flag immediately: TKIP/WEP/open security (caps throughput to 54 Mbps and is insecure), legacy-only PHY modes, 20 MHz on a quiet 5 GHz band, a 2.4 GHz connection when 5/6 GHz is available and strong, and any active VPN or proxy.

=== PHASE 1: CONTEXT (ask me in one list) ===

- Country (for channel and power rules).
- Advertised down/up speeds and the access technology: fibre (GPON/XGS-PON/AE), cable (DOCSIS 3.0/3.1/4.0), VDSL/ADSL, fixed wireless, 4G/5G home internet, or satellite (GEO or LEO).
- Data cap or metered connection?
- Gateway topology: ISP combo gateway only, ISP modem/ONT plus my own router, or ISP gateway plus my own router behind it (possible double NAT). Model numbers.
- Mesh nodes or extenders: how many, model, and backhaul type (Ethernet, dedicated 5 GHz radio, shared radio, MoCA, powerline).
- Whether I can get admin access to the router, and whether it runs stock firmware, Asuswrt-Merlin, OpenWrt, UniFi, pfSense/OPNsense, etc.
- Device count and mix: phones, laptops, consoles, TVs and streamers, cameras, smart-home devices, NAS.
- A wired host on the LAN I could use for LAN throughput tests (desktop, NAS, Raspberry Pi, router with iperf3).
- Symptom profile: always slow vs. time-of-day; one room vs. everywhere; one device vs. all; throughput vs. latency/jitter (calls freezing, game lag) vs. drops/reconnects; started after a specific change?

=== PHASE 2: BASELINE ===

Record every number in a baseline table (location, band, time, test, result). These are the reference for every later re-test.

WAN throughput and responsiveness:
- macOS: networkQuality -v (parallel) and networkQuality -s -v (sequential). Record DL, UL, idle latency and RPM. Under 200 RPM is poor; over 1000 is excellent.
- Elsewhere: speed.cloudflare.com (reports loaded latency and jitter) and the Waveform bufferbloat test, opened in my browser, with me reading the numbers back. Or, with approval, the Ookla speedtest CLI.
- Run at least 3 times. Report median and spread, not a single best run.

Bufferbloat (the most common cause of "fast speed test, bad experience"):
- Run a continuous ping to 1.1.1.1 in parallel with a saturating download, then upload. Report idle vs. loaded median/p95 RTT. A loaded increase of more than about 30 ms is significant; more than 100 ms is severe. Note whether it's worse on download or upload, since the fix differs.

LAN-only throughput (isolates Wi-Fi from the WAN):
- If a wired host is available, run iperf3 (with approval) client → server, both directions (-R), 4 parallel streams (-P 4), 20 s each. Compare against PHY rate. This tells us the Wi-Fi's ceiling regardless of the ISP.

Spatial baseline:
- Repeat the quick tests (one speed test, one 20-ping run, one Phase 0 link snapshot) next to the AP and at the problem location. Report RSSI, MCS and throughput drop per location.

Expected-performance check: tell me what's realistic for this access technology, band, width and client, and how far off the measured numbers are.

=== PHASE 3: FAULT ISOLATION ===

Work up the stack and state which layer the evidence points to:
- Gateway: 100 pings to the default gateway (macOS/Linux: ping -c 100 -i 0.2; Windows: ping -n 100). Report loss, median, p95, max, jitter. Healthy Wi-Fi to a nearby AP: < 5 ms median, p95 < 20 ms, 0% loss.
- Internet: the same to 1.1.1.1 and 8.8.8.8. Also to the first ISP hop, taken from traceroute/tracert.
- Look for periodic spikes (for example a 100 to 300 ms spike every 30 to 60 s). That pattern usually means the client is running background Wi-Fi scans: Location services and WLAN AutoConfig on Windows, AWDL (AirDrop/Continuity) and location on macOS, NetworkManager scanning on Linux. Record it for Phase 5.
- Path: mtr --report -c 100 1.1.1.1 (with approval), or tracert + pathping on Windows. Only treat loss as real if it persists to the final hop. ICMP rate limiting on intermediate routers is not loss.
- Wired control: if I can connect by Ethernet, repeat the speed test and ping runs. If wired is also slow, Wi-Fi tuning won't fix it. Say so plainly and move effort to Phases 6 and 7.
- Verify the wired link negotiated at the expected speed (macOS: ifconfig | grep media; Windows: Get-NetAdapter LinkSpeed; Linux: ethtool <if>). 100 Mbps on gigabit hardware usually means a damaged cable or a bad pair.
- Double NAT and CGNAT: if both of the first two traceroute hops are RFC1918 addresses, there's double NAT. If the router's WAN address is in 100.64.0.0/10, or differs from the public IP that a "what is my IP" site shows, the ISP uses CGNAT. Neither hurts throughput much, but both affect gaming, VPN and port forwarding, and double NAT is an easy fix (bridge/passthrough mode).
- MTU/PMTUD: find the largest unfragmented payload to 1.1.1.1 (macOS: ping -D -s 1472; Linux: ping -M do -s 1472; Windows: ping -f -l 1472; step down until it passes). 1472 + 28 = 1500 is normal. 1464 (MTU 1492) is normal on PPPoE. Anything lower, or black-holing, points to a misconfiguration worth fixing.

=== PHASE 4: RF DEEP DIVE ===

Link quality over time:
- Sample link stats every 2 s for 60 s while idle, then while running a transfer: RSSI, noise, TX/RX rate and MCS, and retries/failures where exposed (Linux station dump counters; macOS wdutil). A high retry rate (> 10%) or an MCS that keeps dropping at good RSSI means interference or contention.

Neighbor and channel survey:
- Scan: macOS system_profiler SPAirPortDataType ("Other Local Wi-Fi Networks"); Windows netsh wlan show networks mode=bssid; Linux nmcli -f SSID,BSSID,CHAN,FREQ,RATE,SIGNAL,SECURITY dev wifi list (or sudo iw dev <if> scan, which I'd run, for full IEs including width and BSS load).
- Table per band and channel: BSS count, count above -70 dBm, strongest neighbor, widths in use. Separately list my own APs/nodes (by BSSID/OUI) so we don't count them as neighbors.
- Channel utilization: where available (macOS wdutil CCA, Linux survey dump busy/active, BSS Load IE channel utilization from neighbor beacons), report the busy percentage. Over 50% on my channel is a real constraint, whatever the signal strength.

Channel and width rules:
- 2.4 GHz: only non-overlapping 20 MHz channels: 1/6/11 (channels 1 to 11 in North America). Where 1 to 13 are allowed, align with the dominant neighbor plan (1/6/11 or 1/5/9/13). Never 40 MHz on 2.4 GHz in a populated area. Co-channel (sharing 6 with neighbors) beats adjacent-channel overlap (sitting on 3 or 4).
- 5 GHz: prefer 80 MHz. Use 160 MHz only if a 160 MHz block is genuinely clear and clients support it. Drop to 40 MHz in dense apartment blocks. Identify DFS channels (52 to 144 in most regions; some regions also have a longer 10-minute channel check for weather-radar channels 120 to 128). DFS often means clean spectrum, but radar detection forces a channel move and a short outage. Ask whether I've seen unexplained 1 to 10 minute drops, and check the router's log for radar or DFS events.
- 6 GHz (Wi-Fi 6E/7, where my country permits): WPA3/OWE only. Use the preferred scanning channels (PSC: 5, 21, 37, ... every 16) so clients discover them quickly. 160 MHz is usually viable; 320 MHz needs Wi-Fi 7 on both ends and open spectrum. Range is short, so it's a same-room/adjacent-room band.

Physical layer:
- Ask about AP placement (height, centrality, enclosures, metal, mirrors, aquariums, concrete or brick walls, floors between AP and client) and antenna orientation on external-antenna routers (a mix of vertical and horizontal helps devices held in different orientations).
- Local interferers on 2.4 GHz: Bluetooth on the same client (headphones, controllers; combo chips time-share the radio), USB 3.0 ports, hubs and SSD enclosures near the adapter or dongle, microwave ovens, baby monitors, older cordless phones, wireless video senders. Moving the client to 5/6 GHz sidesteps most of these.

Mesh and extenders:
- Identify each node's backhaul (Ethernet, dedicated radio, shared radio) and its link rate/RSSI to its parent (from the vendor app/admin page). A shared-radio wireless repeater halves effective airtime per hop. Recommend Ethernet backhaul (or MoCA, or powerline as a last resort) where feasible. Place wireless nodes where their backhaul link is still at about -65 dBm or better, not where the client coverage is already poor.
- Check which node this client is actually associated with (by BSSID). Clients that "stick" to a distant node are a common, fixable cause.

=== PHASE 5: CLIENT STACK AUDIT (read-only; propose changes for Phase 10) ===

All platforms:
- Driver age and version vs. the vendor's latest (Intel, Realtek, MediaTek, Qualcomm, Broadcom). Outdated Wi-Fi drivers are a top cause of low MCS, roaming bugs and drops on Windows and Linux.
- VPNs, security agents, traffic-inspecting antivirus, ad blockers and system proxies: measure with and without them where I'm able to toggle them (I toggle them myself).
- ECN status, and the congestion control in use where visible.

Windows:
- Adapter advanced properties: Roaming Aggressiveness, Preferred Band, MIMO Power Save Mode, 802.11n/ac/ax/be mode, channel width for 2.4/5, Packet Coalescing, U-APSD, Throughput Booster (a vendor option that is unfair to other clients; leave it off). Recommend values with reasoning; don't change them blindly.
- Power: the adapter's "Allow the computer to turn off this device" setting, and Power Options → Wireless Adapter Settings → Power Saving Mode (Maximum Performance on AC).
- netsh int tcp show global: receive window auto-tuning should be "normal". "disabled" or "highlyrestricted" caps throughput on high-BDP links. Check the ECN capability.
- Delivery Optimization (peer-to-peer update sharing): check whether uploading to the internet is enabled, and the bandwidth limits.
- Background scan spikes: if Phase 3 showed periodic spikes, check location services and apps that poll for Wi-Fi networks. Don't recommend disabling WLAN AutoConfig. It breaks Wi-Fi management.
- Optional and experimental (Windows 11 24H2+): BBR2 congestion control via a netsh supplemental template. Present it as experimental, upload-only benefit, with a known history of side effects. Off by default in the plan.

macOS:
- AWDL (awdl0) causes periodic latency spikes on the infrastructure link while it hops channels for AirDrop, AirPlay, Sidecar, Universal Control and Continuity. Test with sudo ifconfig awdl0 down (temporary, comes back on reboot or when those features are used), for me to run if the spike pattern was seen. Explain what stops working.
- Private Wi-Fi Address (rotating MAC) status, in case the router has MAC-based QoS, reservations or blocks.
- Wi-Fi "Low Data Mode", iCloud Private Relay and Limit IP Address Tracking: note whether they're on and their latency/throughput effect.

Linux:
- Power saving: iw dev <if> get power_save. If it's on, propose NetworkManager wifi.powersave = 2 (disable) via a conf.d drop-in, with the rollback.
- Regulatory domain: if iw reg get shows country 00 (world) or the wrong country, propose setting the correct one (the legitimate fix described in the ground rules).
- Driver module options (for example iwlwifi 11n_disable, power_save, bt_coex_active, and the equivalents for other drivers): read them via modinfo / /sys/module/*/parameters, and flag anything non-default.
- sysctl net.ipv4.tcp_congestion_control, net.core.default_qdisc, net.ipv4.tcp_ecn. Propose BBR + fq only as an upload-side optimization, and say it doesn't change download speed.
- Firmware package age (linux-firmware) relative to the kernel.

=== PHASE 6: ROUTER / GATEWAY AUDIT ===

Open the admin UI for me (open on macOS, start on Windows, xdg-open on Linux, pointed at the gateway IP) or tell me which screen in the ISP/vendor app to use. I log in myself. Then walk through, and ask me to read or screenshot:

- Firmware version vs. latest. Uptime. CPU and RAM usage, both idle and during a speed test. A router pegged at 100% CPU during the test is the bottleneck.
- WAN: link type, negotiated WAN port speed (a 100 Mbps negotiation on a gigabit line is a cable or port fault), IPv4/IPv6 status, MTU, PPPoE vs. DHCP, and whether the WAN address is public, CGNAT, or private (double NAT).
- Queue management: SQM / Smart Queues / Adaptive QoS / bandwidth limiter, and which algorithm it uses (CAKE and fq_codel are the good ones). Hardware NAT acceleration or flow offloading status: on many consumer routers, enabling QoS/SQM disables offload and the CPU then caps throughput. Determine whether this router can shape my line rate in software.
- Per radio: SSID layout (one name across bands vs. split), channel, width, control channel, auto-channel behaviour, transmit power, PHY modes enabled (legacy 802.11b allowed?), WMM (must be on; without it 802.11n/ac/ax drop to 54 Mbps), minimum and basic data rates, beacon interval, DTIM, airtime fairness, beamforming, MU-MIMO, OFDMA, Target Wake Time, band steering, 802.11k/v/r, MLO (Wi-Fi 7), and a separate IoT/guest SSID.
- Multicast: IGMP snooping and multicast-to-unicast (multicast enhancement). Multicast floods from cast/AirPlay/Sonos/mDNS-heavy networks are sent at the lowest basic rate and eat airtime.
- Security: WPA3/WPA2-AES, PMF, WPS (should be off), UPnP (note the trade-off), remote admin (should be off), and whether the admin password is still the default.
- Connected clients with their band, RSSI and PHY rate if the router shows them. Identify the slowest 2.4 GHz clients, which consume disproportionate airtime.
- Traffic/bandwidth monitor, if it has one: top talkers over the last 24 h.

=== PHASE 7: WAN / ACCESS LINE AUDIT ===

Collect line health, which is the evidence an ISP accepts:
- Cable (DOCSIS): the modem status page (commonly 192.168.100.1, or the gateway's status page). Downstream power (roughly -7 to +7 dBmV ideal), SNR/MER (≥ 33 dB for 256-QAM; higher for OFDM), upstream power (roughly 35 to 51 dBmV), and correctable vs. uncorrectable codewords (uncorrectables climbing over time = line noise). Also the number of bonded channels and the OFDM/OFDMA lock on DOCSIS 3.1.
- DSL: sync rate vs. attainable rate, SNR margin (≥ 6 dB), attenuation, CRC/FEC/ES counters, and retrains or resyncs in the log.
- Fibre: the ONT's optical RX/TX levels, if exposed (for GPON, RX typically -8 to -27 dBm), and the link state.
- 4G/5G home internet: RSRP, RSRQ, SINR, band/cell, NR vs. LTE anchor. Suggest window placement or an external antenna position test.
- Satellite: obstruction stats (LEO) and the expected latency range, so we don't chase physics.
- Time-of-day pattern: if Phase 1 says evenings, propose a lightweight scheduled measurement (for example a ping/speed log every 15 to 30 minutes) to separate congestion in the ISP's node from issues inside the home. With a data cap, use ping/latency logging only.

=== PHASE 8: DNS AND PROTOCOL CHECKS ===

- Resolver latency: time cold and warm lookups for about 10 popular plus 5 long-tail domains against the current resolver, the router's resolver, and 2 to 3 public resolvers (dig @<ip> <name> +stats on macOS/Linux; Resolve-DnsName with Measure-Command on Windows). Report the median and p95. Recommend changing DNS only if the current resolver is clearly slower (for example > 20 to 30 ms median worse) or unreliable. Note that DNS affects time-to-first-byte, not throughput.
- Check whether the router's DNS proxy is slow or overloaded (a common problem on cheap ISP gateways).
- IPv6: is it available end to end? Is it broken (AAAA resolves but v6 connections stall, which causes Happy Eyeballs fallback delays)? Test with curl -6 / curl -4 timing to a dual-stack site, or a test-ipv6 style site.
- Optional debloat: network-wide ad/tracker blocking (Pi-hole, AdGuard Home, NextDNS, or the router's built-in equivalent) to cut page weight and background telemetry. Mention the trade-offs (breakage, a single point of failure, sometimes adding latency if self-hosted on weak hardware).

=== PHASE 9: CONSUMERS AND DEVICE INVENTORY ===

Traffic on this host:
- macOS: nettop -P -L 1 -J bytes_in,bytes_out ; Windows: Resource Monitor → Network, or Get-NetTCPConnection joined with Get-Process ; Linux: ss -tunp, or nethogs with approval.
- Flag the heavy hitters: cloud sync (iCloud, OneDrive, Google Drive, Dropbox), photo/video uploads, backups (Time Machine, Backblaze, Windows Backup), OS and game updates (Steam, Battle.net, Xbox/PlayStation), P2P update sharing, torrent clients, 4K/8K streams, camera uploads, and browser tabs with live video. For each, give the throttle, pause or schedule option.

Other devices on the LAN:
- arp -a / ip neigh, plus the router's client list once I'm logged in. Look up the vendor from each MAC's OUI (the first 3 octets). The locally administered bit (second hex digit 2, 6, A or E) means a randomized private MAC, not a stranger.
- Build an inventory table: name, IP, MAC (OUI), vendor, band, RSSI/PHY rate (if visible), and a guessed role.
- Highlight: old 2.4 GHz-only devices stuck at low MCS (airtime hogs), cameras uploading 24/7, and anything I still can't identify after we go through the list together. Don't block anything yet.

=== PHASE 10: FINDINGS AND RANKED PLAN ===

Summarize the findings per layer with evidence and confidence. Then give a ranked fix table with these columns: #, fix, layer, mechanism (why it helps), expected impact (high/medium/low, with the metric it should move), risk, downtime, effort, rollback.

Rank by expected impact per unit of risk and effort. Candidate fixes to consider (include only those the evidence supports):
- Pause or schedule heavy background consumers.
- Reposition the AP/nodes; move mesh backhaul to Ethernet/MoCA; re-place wireless nodes by backhaul RSSI.
- Get the problem client onto 5/6 GHz: a band-specific SSID, preferred band, or band steering tuning.
- Channel and width changes based on the survey; avoid or embrace DFS deliberately.
- SQM with CAKE (or fq_codel): shape to about 90 to 95% of the measured stable upload and 85 to 95% of the download. Set the link-layer overhead correctly (docsis for cable; ethernet for most fibre; pppoe-ptm or bridged-ptm for VDSL; atm variants for ADSL; +8 for PPPoE). Enable per-host fairness (dual-srchost/dual-dsthost or the vendor equivalent). If the router can't shape at line rate, propose shaping upload only, or a capable device.
- Fix double NAT: bridge/passthrough mode on the ISP gateway, or put my router in AP mode.
- Disable legacy 802.11b rates and raise the minimum/basic rate on 2.4 GHz (for example 6 or 12 Mbps), if no ancient devices depend on them.
- Enable WMM, airtime fairness, multicast-to-unicast, and IGMP snooping where they're off.
- Lower 2.4 GHz transmit power in multi-AP setups to improve roaming and reduce co-channel interference. Never increase it beyond the defaults.
- 802.11k/v (generally safe); 802.11r in adaptive/mixed mode only if every client copes. Test IoT afterwards.
- Separate IoT/guest SSID on 2.4 GHz at 20 MHz, WPA2-AES if legacy devices require it, so the main SSID can run WPA3/transition mode.
- Firmware updates for the router/nodes; driver updates for the client.
- Client OS fixes from Phase 5 (power saving, roaming aggressiveness, preferred band, TCP auto-tuning back to normal, AWDL handling, Linux power_save/regdomain).
- Wired connections for stationary high-bandwidth devices (TV, console, desktop, NAS): every device moved off Wi-Fi frees airtime for everyone else.
- DNS resolver change or IPv6 fixes, only if Phase 8 justifies them.
- ISP escalation, if Phases 3 and 7 point upstream.
- Hardware upgrade, last, with specifics: only if the AP is Wi-Fi 4 or older, can't do SQM at line rate, or the coverage problem can't be solved with placement or backhaul.

Explicitly reject these common myths unless evidence supports them: "TCP optimizer" registry tools, disabling Nagle system-wide, guessing MTU values, maxing out transmit power, 40 MHz on 2.4 GHz, disabling IPv6 "for speed", and changing DNS to fix throughput.

Then ask which fix to start with.

=== PHASE 11: CHANGE EXECUTION LOOP ===

For each approved fix:
1. Snapshot the current setting (I screenshot or note it; you record it in the log).
2. Confirm the downtime window if it will disconnect clients (radio changes, reboots, firmware).
3. Give me the exact steps or command (privileged commands are for me to run).
4. Wait for reassociation/convergence (for example 2 to 5 minutes after a channel change, or the full DFS channel check if applicable).
5. Re-run the specific baseline tests this fix targets, plus a quick sanity check (gateway ping, one speed test), at the same location.
6. Report before vs. after for the targeted metric. Keep it or roll it back. Update the log.

=== PHASE 12: SECURITY HARDENING ===

- WPA3-SAE, or WPA2/WPA3 transition mode, on the main SSID; WPA2-AES on a legacy IoT SSID if required. Never WEP, TKIP or open (except OWE on 6 GHz). PMF optional or required as clients allow.
- WPS off, remote administration off, UPnP reviewed, admin password changed from the default (I set it in the UI myself).
- If a device I confirm isn't mine is present: rotate the Wi-Fi passphrase (warn me that every device must be re-joined, and plan the IoT re-onboarding), or block it by MAC in the router as a stopgap (MACs can be spoofed).
- Put the guest network and IoT on an isolated SSID or VLAN where supported.

=== PHASE 13: VERIFICATION AND REPORT ===

- Re-run the full baseline (same tests, locations and times of day as far as possible) and present a before/after table: DL, UL, idle latency, loaded latency (down/up), RPM or bufferbloat grade, gateway ping p95 and loss, LAN iperf3, RSSI/MCS per location.
- List every change made, with its rollback, and anything left unresolved, with next steps.
- If the bottleneck is upstream, draft a concise ISP support ticket: plan speeds, wired speed test results (with timestamps), ping/packet-loss and mtr evidence to the first ISP hop and beyond, line stats from Phase 7 (power, SNR, uncorrectables, resyncs, optical levels), time-of-day pattern data, and the troubleshooting already done (wired test, reboot, firmware, no double NAT), so frontline support can skip the script.
```

## Notes

- **Safe by design.** The agent doesn't run privileged commands, never asks for credentials, and makes no change without explicit approval and a rollback.
- **Works without an agent.** On a chat-only assistant, run the commands it suggests and paste the output back.
- **Data usage.** WAN speed tests can use hundreds of megabytes to several gigabytes on fast lines. The prompt warns before each one when you tell it you have a cap.
