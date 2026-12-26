# 02 - Build: put the machine together

First time? Budget a relaxed half day (2–4 hours of hands-on plus pauses). It's not as scary as it looks, and nearly every part is **keyed** so it only fits the right way: if it doesn't fit, it's not oriented right; just stop and look (take a tea break if you want), don't force.

## Before you start

**Tools and space**

- A small precision screwdriver. A flexible set that works for your hands is best. iFixit makes a good one, but anything similar is fine.
- A little box or tray to hold screws (they all look alike and roll away easily).
- A clean, flat, non-carpet workspace (a wooden table or cleared floor area, or a big cardboard box on a table). Never on carpet, never directly on a conductive box.
- A flashlight app or functionality on your phone helps.
- Anti-static strap: optional. Touching an unpainted metal part of the case before handling parts is a good habit. (Static damage is rare, but the habit is free.)

**Safety**

- Everything stays unplugged until the very end.
- The power switch stays **off** until first boot.
- Don't press the case power button until everything is in.
- Don't short pins: avoid anything metal (no coins, screws, or jewelry) touching the board.
- **Always use the screws that came from the vendor.** Boards, cases, and coolers use different screws.

## The order (and why)

Do the delicate board parts **out of the case**, while the board lies on its box:

1. Install CPU
2. Insert RAM
3. Install hard drive
4. Put the cooler / heat sink onto CPU
5. Then put the mainboard into the case
6. Plug in the front panel + USB cables from the case into the board
7. Install and mount the power supply
8. Install the GPU into the PCIe slot
9. Run the power cables for the board and GPU
10. Final check that everything is connected and also properly mounted
11. **first boot**

> In very compact (mini-ITX) cases, some steps are easier with the board already in the case so feel free to install the board first if you have a small work area.

## 1 - Install CPU

- Lift the socket's cage/latch (it looks like a small gate; there are a few different latch designs, so follow your board's manual).
- Find the **keying mark** (a triangle or notch) in the corner of the socket on the board and on the CPU. Match them.
- There are many tiny pins on the CPU and the socket. **If the CPU is misaligned you can break both the CPU and the socket.**
- Place the CPU flat, keys matched. To check: put a finger on the CPU and gently wiggle it back and forth. If it moves, the pins aren't fully seated, so lift it, recheck the key, and place it again so all four corners are even.
- Close the cage.

## 2 - Insert the RAM

- DDR5 seats differently from DDR4, so make sure your RAM matches the board (DDR4 vs. DDR5, and generation).
- Almost everything on the board is keyed: line up the gap in the middle of the stick's pins with the notch in the slot before pressing. This is the rule for every connector in this build: pins, notches, and little dimples should line up between plug and socket before you push.
- Push evenly on both top corners or the RAM until it clicks.
- If you only have two sticks, use the slots your board manual recommends (often the 2nd and 4th from the CPU).
- Testing tip: install **one** stick for first boot; add the second only if it won't start.

## 3 - Hard drive storage

- Find the M.2 slot on the board (a short angled slot); check for its standoff screw and retaining screw/clip.
- Insert the drive at the marked angle, fasten gently.
- Some boards ship with an M.2 heatsink, and some hard drives already come with their own heat sink built in. Check whether you need one and whether your case has room for the thickness.

> 📝 **What happened to us:** we didn't check the storage mounting area beforehand and had to improvise a bit of sticky tape to mount the drive. Improvisation can be a nice way to fit together bits of a computer — but the compatibility checklist is how you avoid needing it.

## 4 - CPU cooler / heat sink

- Follow the cooler's instructions for the mounting setup; these will tell you exactly how to set up the mounts before the cooler goes on. For example, on our install we had to remove the plastic mounts first.
- Also check the board manual for any special cooler placement notes.
- Thermal paste is not glue. You want a high-quality thermal *paste* (air bubbles between CPU and cooler are bad for heat transfer because air is a poor conductor). If the cooler doesn't include paste, buy a tube of any reputable brand.
- Apply a small pea-sized dot in the center of the CPU. A little squeezing out at the edges is fine; just don't let it drip onto the board.
- Place the cooler centered, then gently wiggle it in circles with light pressure so the paste spreads evenly.
- Screw the cooler into its mounts **in turns**, a little on one side, a little on the other until the pressure is even.
- Plug in the cooler's fan(s) on the board's **CPU_FAN** notation. Some BIOSes get angry if the CPU fan isn't on the right connector.
- We recommend first leaving the fans outside of the case but plugged in if you have a smaller case, because you might need to run some cables first before everything gets locked in.
- Fan connectors are keyed too: look for the guiding lines/dimples on the plug that match the socket.

> 📝 **What happened to us:** our board only had one CPU-fan power connector, so it came with a splitter that powers two fans from one connector. Ours also had RGB lighting with its own extra header. Fun tip: wave bye to your CPU before you cover it up, and thank it for its hard work.

## 5 - Mainboard into the case

- Check the case: the standoffs (longer looking screw-like connectors) should be installed **only** where the board has holes (a stray standoff can short the board). The I/O shield (face with USB and external) should be clipped into the case area exposed to the outside (check your case instructions).
- Ground yourself (touch unpainted metal, take a deep breath and smile) and then pick up the board and lower the board into the case. It should line up by itself because it is a standard size.
- Don't touch the contacts, traces, or metal edges when it's in.
- Screw the board in with the vendor's screws so that it's snug, not crushed.

## 6 - Power supply

- Fit the PSU into its case bay, and use the case manual and any instructions from the power supply to ensure the fans and wires are oriented properly.
- Leave the cables loose for now; route them when everything else is in.

## 7 - Front panel + USB headers

- Connect the front panel buttons/LEDs (power, reset, USB 3.0 header) per the board manual (and look at your case manual for reference). Follow the pinout diagram carefully.

## 8 - GPU

- **Before** installing the GPU, plug in anything it might block: front-panel headers, USB headers, fan cables, so you don't have to move it again.
- Seat the card in the top PCIe x16 slot until it clicks. If it doesn't click, stop pushing and look if the keyed part of the GPU is fitting correctly into the case.
- Make sure it's supported correctly: by the case (some cases have a support bar to install) and by the board.
- Check that the GPU doesn't block other connectors, and that cables don't get in the way of its fans.
- Screw it into the case.

> 📝 **What happened to us:** our GPU had screws that go into the front of the case, and that was enough to hold it up properly.

## 9 - Power cables

Your PSU came with a bunch of funky-looking cables so everything gets power. Run them from the PSU to the board and cards.

- **24-pin** main board connector.
- **CPU power** (8-pin EPS, or 8+4) fits into a part of the board (look at you board manual), *not* the PCIe one.
- **GPU power** (8-pin PCIe and/or 12VHPWR): check the GPU's required connector count in its manual.
- Again: pay attention to keying for the power connectors and cables. Everything should match before you push it in, and apply even pressure.
- Check your mainboard manual (with the exact version) for whether it needs one or several of each.
- You may need to move fans or things around to get every cable installed.
- If you left the fans out for more mobility, now you can snap them into the heat sink/cooler.

## 10 · Final check, then first boot

Before you power on:

- [ ] No loose screws or standoffs anywhere on or under the board
- [ ] All connectors fully seated (24-pin, CPU 8-pin, GPU power, RAM, M.2)
- [ ] Nothing blocking the fans
- [ ] Front panel cable connected to the board
- [ ] PSU switch still **off**, power cord plugged in
- [ ] Plug in your keyboard, monitor and mouse via your USB / monitor connectors.

Then:

1. Flip the PSU switch **on**.
2. Press the case power button.
3. Expect fans to spin and (usually) a beep or logo.
4. Tap `Del` or `F2` to enter the BIOS. (usually optional step on first boot)
5. Verify everything is detected: CPU name, RAM amount and speed, the hard drive, and the GPU.
6. Enable XMP for Intel/EXPO for AMD so the RAM runs at its rated speed (it boots at a safe default speed otherwise).
7. Set the boot order to the USB stick.
8. Boot the USB stick and install the OS > continue in [04 - Software](04-software.md).

## When it doesn't work

| Symptom | First things to try |
| --- | --- |
| Nothing happens (no fans, no light) | PSU switch, power cord, outlet, front-panel power button header |
| Fans spin, no display | Reseat RAM (one stick, correct slot); reseat the GPU; check the monitor input and cable; recheck GPU power cables |
| POST/beep, but no OS | Boot order set to USB; try a different USB stick |
| RAM detected at wrong speed | Enable XMP/EXPO in BIOS |
| GPU not detected | Reseat; recheck PCIe power; check `lspci` (Linux) after OS install; update the board BIOS |
| "CPU fan error" in BIOS | Fan plugged into the **CPU_FAN** header; some BIOSes let you mark the header as fanless (do this knowingly) |
| Nothing helps | Clear CMOS (jumper or coin-cell per the board manual), start over with one RAM stick |

**The software debug ladder** (once the OS is running): Check drivers for GPU software (CUDA/ROCm). Check Python libraries if needed. Verify each layer before moving to the next: `nvidia-smi`, then `torch.cuda.is_available()`, then a real run. Details in [04 - Software](04-software.md).

## Build-day checklist

- [ ] Tools, screw tray, and a flat clean workspace ready
- [ ] CPU in, cage closed
- [ ] RAM in (one stick for first boot)
- [ ] M.2 / Hard drive in
- [ ] Cooler or heat sink on, fans on CPU_FAN
- [ ] Board in case, standoffs correct
- [ ] PSU in
- [ ] Front panel + USB headers connected
- [ ] GPU in, supported
- [ ] 24-pin, CPU 8-pin, GPU power seated
- [ ] Loose screws swept away
- [ ] Monitor, keyboard and mouse connected
- [ ] First boot: everything detected, XMP on, OS install ready
- [ ] Final step: get the machine connected to the internet for OS install (ethernet cable to home router)

---

< Back to [01 - Buy](01-buying.md) or Forward to: [03 - Network](03-network.md)
