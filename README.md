<img width="170" height="170" alt="image" src="https://github.com/user-attachments/assets/e7295c6f-4b3e-413e-8018-f2488507d06c" />

I've been chasing a clean root for the Quest line for longer than I want to admit. Every few months Meta would push a firmware, something would shift under the hood, and whatever half-working method the scene had cobbled together would stop working by the weekend. You'd spend a Saturday re-flashing, a Sunday re-patching, and by Monday the headset was back to factory-locked and judging you from the shelf.

Coffee is what came out of being tired of that.

It's a one-shot root. You run it once, the headset comes up rooted, and it stays rooted. Through reboots. Through sleep cycles. Through the OTAs that would normally undo everything, because Coffee ships with an updater blocker that holds the line until you decide you want to move to a newer firmware on your own terms. No tether to a PC after the first pour. No daily ritual. No "works until Tuesday." Just root, the way it should have been from day one.

What it actually does

Under the surface, Coffee lands a payload at the bootloader stage, patches the signature chain in place so the system trusts what comes next, leaves SELinux permissive (configurable if you want it stricter), and installs a Magisk-style su daemon that survives a factory reset. The hiding layer is there too, for the apps that like to peek at whether the device looks stock. The OTA blocker sits above all of it, quietly dropping update checks so your firmware doesn't get pulled out from under you while you're asleep.

Once it's done, you get the headset you actually paid for. Full filesystem access. Sideload without the ADB dance. Custom runtime services. Overlay injection at the compositor layer, which is where the interesting modding work lives. Unsigned APK install. System-level mod loading for the games and apps that have hooks worth hooking. The parts of the Quest that Meta keeps behind the curtain — all of it, on tap.

What it's tested on

Quest 3 — every storage tier, every retail firmware up to the current public build. This is where Coffee got the most hours; if you're on a Q3, you're on the well-worn path.
Quest 3S — every storage tier, every retail firmware up to current. Same kernel family as the Q3, same story.
Quest 2 — 128GB and 256GB, every retail firmware up to current. The old workhorse. Still supported, still gets patches.

What it won't touch

Quest Pro, Quest 1, and Vision Pro aren't in scope. Different hardware, different boot chains, and I'd rather ship nothing than ship a maybe. PCVR-only setups don't need Coffee in the first place — the headset is a display there, and the interesting surface is on the PC.

A few honest notes before you pour

Rooting voids your warranty. Meta can and does soft-ban rooted headsets from some of their first-party social features if they notice. Coffee's hiding layer handles most of what they look for, but "most" isn't "all," and the arms race moves. If your headset is your only one and you can't afford to brick it, take the time to read the recovery section before you run anything. There's a rollback path. Use it if something feels wrong.

Also: back up your saves. I know. Back them up anyway.

Who's behind it

Coffee is built and maintained by my best friend Federpy, with a lot of help from the people in the Discord who sit through my 3 AM "does this crash on your unit too?" messages. If you want to follow along, break things with us, or just lurk — the link is in the channel description.
Join Discord https://discord.gg/UdapExHTR
