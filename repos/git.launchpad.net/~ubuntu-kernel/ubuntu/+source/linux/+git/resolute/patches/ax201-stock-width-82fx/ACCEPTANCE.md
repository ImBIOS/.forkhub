# Acceptance criteria

## Check the stock driver on the laptop

1. Confirm that the original Ubuntu module is loaded and Secure Boot is enabled. Record the kernel, firmware and hardware model. Keep the access point, location and channel fixed between measurements.
2. Confirm that the indoor access point advertises 80 MHz. For the [reported case](https://github.com/ImBIOS/ax201-indonesia), the primary channel was 149 and the center frequency was 5775 MHz.
3. Run the [read-only Linux diagnostic](https://github.com/ImBIOS/ax201-indonesia/blob/main/check_wifi.py). Compare the negotiated width, self-managed country and rules covering the primary channel. Omit network names, device addresses, serial numbers and full system logs from reports.
4. Check reconnection, DNS and HTTPS. Repeat after a fresh boot on the same kernel. Record interruptions separately from throughput.

**Resolved** means the stock driver connects at 80 MHz on both boots and connectivity stays healthy. Keep that driver.

**Reproduced** means the stock driver repeatedly connects at 20 MHz under the original conditions and the radio still reports the corresponding width restrictions. Report the observations upstream.

**Inconclusive** covers a different country, channel or access point, missing rules or inconsistent measurements. Download speed alone cannot distinguish these cases.

## Rehearse the update and fallback separately

Use an isolated Secure Boot guest, disposable credentials and simulated radio readings. Verify that the guest starts with the stock driver, repeats approval without replacing an accepted artifact, and rejects changed inputs or an untrusted module. Test an interrupted trial, a failed module load and lost connectivity. Each failure must leave a bootable stock path. A guest pass cannot establish physical Wi-Fi performance or equipment approval.

A December 2026 rehearsal upgraded an isolated Ubuntu guest from 7.0.0-56 to 7.0.0-61. It covered 23 guest boots and four nested boots with a test-specific eligibility rule. The host stayed unchanged. The result applies to those inputs only.
