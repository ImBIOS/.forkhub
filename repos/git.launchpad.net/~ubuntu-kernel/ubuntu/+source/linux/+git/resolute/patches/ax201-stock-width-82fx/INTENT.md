---
id: ax201-stock-width-82fx
target_repo: git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute
title: Recheck Intel AX201 channel width after Ubuntu updates
target_area: ["drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.c","drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.h","drivers/net/wireless/intel/iwlwifi/iwl-config.h","drivers/net/wireless/intel/iwlwifi/fw/api/nvm-reg.h","drivers/net/wireless/intel/iwlwifi/mvm/nvm.c","net/wireless/reg.c","include/net/regulatory.h","include/uapi/linux/nl80211.h"]
status: draft
version: "1.0.0"
author: ImBIOS
source_url: null
imported_at: null
last_realized_against_commit: null
---

# When can the laptop keep the stock driver?

Prefer Ubuntu's signed driver after every kernel or firmware update. Keep security updates, Secure Boot, the correct regulatory country and a bootable stock kernel in place.

The [original report](https://github.com/ImBIOS/ax201-indonesia/blob/main/support-note.md) describes one Intel AX201 on a Lenovo 82FX in Indonesia. The indoor access point offered 80 MHz on channel 149. The radio reported the correct country but restricted the connection to 20 MHz.

Review changes in firmware response parsing, channel flags and the kernel's regulatory rules. Record the exact Ubuntu build, driver and firmware versions. A source comparison can tell you where to investigate. Only a test on the physical radio can establish what it negotiated.

If the stock driver works at the intended width and the connection stays healthy across boots, retire the local workaround for that build. Otherwise keep the stock recovery path and document the result for the vendor. This intent authorizes no radio override, signing operation or installation.
