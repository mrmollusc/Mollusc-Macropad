---
title: "DIY Macropad"
github: "https://github.com/mrmollusc/Mollusc-Macropad"
description: "A macropad comprised of 2 rows of 3 keys (mech and magnetic), a rotary knob (for audio/video) and a small LCD screen. The device is controlled by an xiao seeed studio esp 32 s3 plus and will fit in a 3d-print enclosure, possibly with clear acrylic. This will be my first true hardware project, spurred on by HCB half-life. The macropad is very cost inefficient but will be my first time assembling, soldering and writing C++ firmware. Anything to look cool at school right??????????????"
created_at: "2026-12-18"
total_time: "15h 24m"
---

# December 21, 2026: Created Schematic For Keypad
<!-- fabricate:entry 7182 -->

uhhhh I used KiCAD to make a schematic for my keypad. I originally wanted 4 hall keys but i changed it to 2 hall and 2 mechanical. For each key I included a neopixel for lighting. I had trouble looking around on google for a screen which was both small and had high resolution, settling on an OLED. However, that didn't support colour and would have colour burn problems so I switched to an LCD display.

![](https://fabricate.hackclub-assets.com/ada62153b1cd431fd1c0667390eabd175e06f23ace5509e120d6b54c8be69044/image-png/image.png)
![](https://fabricate.hackclub-assets.com/eb98ddbe2e02c58d8dd46a11ee261a8732812ad96dc09f5523e518c657f8768d/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/jdQJixGNY8sv

**Total time spent: 1h 18m**

# December 21, 2026 (entry 2): Routed the PCB
<!-- fabricate:entry 7184 -->

On the 19th I arranged my layout. I originally wanted a WASD key layout but my OCD ahh didn't know how that would incorporate the rotary and display. THerefore, I made it a square instead, with a row of mechanical keys at the top and hall keys at the bottom. The RP2040 and most other components were reverse mounted, keeping the PCB mostly clean. I had problems deciding where my rotary knob and LCD would go so I actually redid most of the wiring after my first prototype (1:26 in lapse). I made the LCD and rotary align between the 2 4 keys, centering them along the horizontal center axis.

![My first iteration](https://fabricate.hackclub-assets.com/53a1b2bcd6cc3bcae300a50420318b73afa1a159ec418864cd024b457d9d7d02/image-png/image.png)


After I copper GND poured, I had a bit of trouble resolving DRC errors, since my NEOPIXELS were isolating GND patches, so I had to create vias for them manually. Finally I fixed the silkscreen and added a small banner. For my next entry, I want to add a few more decorative elements such as a chibi, the HCB logo and decals.

![End product](https://fabricate.hackclub-assets.com/33faf3a27ecd821f0f595f446e99e16f4170f9642a925076441f0606447ee4d6/image-png/image.png)
![3D](https://fabricate.hackclub-assets.com/6efa78add35504ed20160ac9cb946ee203710a8b6d76e836c725a19aad0258e1/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/VUb6RxGspbo_

**Total time spent: 2h 48m**

# December 23, 2026: Prototype iteration 2
<!-- fabricate:entry 7512 -->

After a somewhat sleepness night, I realised that having the keys on the far right seemed unbalanced, so I changed it to put the keys in the center of my macropad. I thought that ergonomics would be bad, and space would be left over so I restarted the PCB by creating a portrait shaped macropad instead.

![](https://fabricate.hackclub-assets.com/c2ea515b97beba31682ec2278c1653f0c44ecf6f8ab509dd5b48773df19c1405/image-png/Screenshot%202026-12-22%20221551.png)

This layout (+ an RGB led for backlighting some art I want to make on the board) hit the pin limit for the xiao rp2040.

Timelapse: https://lapse.hackclub.com/timelapse/VRwF6MWJ8LBS

**Total time spent: 1h 48m**

# December 23, 2026 (entry 2): Prototype iteration 3
<!-- fabricate:entry 7514 -->

Today I decided to move away from the RP2040 and make my macropad more usable by switching to a larger board (xiao esp32 s3 plus), which could support data lines to an additional hall and mechanical key, full support for the LCD (which I switched to 0.85"). This also meant switching the orientation back to landscape, with it now measuring around 45 x 110mm in size. The new layout has the LCD display landscape at the top left of the board. Below it is room for my soldermask art (which has backlit LED). To the right of that is my 2x3 key array. The top row is mechanical and the bottom row is hall effect. The top right holds my rotary encoder while below that is empty space which the hack club logo fills.
![](https://fabricate.hackclub-assets.com/68e6755260b7b00c31f6083a1cfe320960b622630e4392a9bcc2a4800bf686ca/image-png/Screenshot%202026-12-23%20141741.png)
![](https://fabricate.hackclub-assets.com/f6d9be51c139158bb7c27a2963d0e7213b7f06ae48fe7a39475892fd9671a6a4/image-png/Screenshot%202026-12-23%20175307.png)
![](https://fabricate.hackclub-assets.com/815b78e7df76a5952fda0e4d434557c2cf2f29e029209b319be431fa4b91a734/image-png/Screenshot%202026-12-23%20190203.png)

I am happy with its current state and will spend the next few days drawing my SVG art before finalising my PCB, writing BOM, thinking about firmware and applying for grant. All parts are available on Ali Express

Timelapse: https://lapse.hackclub.com/timelapse/7Y-Q6ZK2_7B5
Timelapse: https://lapse.hackclub.com/timelapse/tHjiTzaVqLEt

**Total time spent: 3h 30m**

# December 25, 2026: Cost Optimisations (while arting PCB)
<!-- fabricate:entry 7743 -->

While doing some shopping today on AliExpress, I realised my total cost was over $70 AUD, or a few dollars over the $50 USD grant amount. Originally, I was planning on using 3 gateron mechanical keys and 3 gateron jade keys, but both cost 15 dollars. The image shows the precheckout cart cost, where all the $1.49 items will scale to something higher. In this case, the XIAO jumped to $25, the brown keys jumped to $15 and the resistors, capacitors and LEDs jumped to upwards of $5 each.

![](https://fabricate.hackclub-assets.com/9b9575dde6d7058742a8360e4e40a0456097a2068f6b0b7c0e93490f84540bea/image-png/Screenshot%202026-12-25%20185732.png)

Since I reckoned that I couldn't actually squeeze everything, INCLUDING JLCPCB costs, I split the costs into AliExpress (to be covered by grant) and PCB (out of own pocket). By removing the capacitors, resistors and LEDs, I got the cost down to $62 ($69 AUD after checkout, or $45 USD).

My final lineup is: (Item : Name | Price)
Chip: XIAO Seeed Studio ESP32 S Plus | $13.65
Mechanical Keys: KTT Kang White V3 (10pcs) | $8.19
Magnetic Keys: Kali White Horse (10pcs) | $14.85
Rotary Encoder: EC11 + Knob | $2.94
Keycaps: PC Transparent (13pcs) | $3.38
LCD Screen: 0.85" THT LCD 128x128 | $5.19
Hall Sensors: 49E Hall Effect Sensor (10pcs) | $3.52
Data Cable: Ugreen USB A-C 50cm | $1.49

The rest is covered by JLCPCB production, in other words my pocket.

![](https://fabricate.hackclub-assets.com/cb7a38bd84775e48c263f3a920650bdef802f401fae8b1c4fc731fb4254c1572/image-png/image.png)
![](https://fabricate.hackclub-assets.com/048757cb12bae13a2e6c06956fa6700258de59dff4911aa84e22f069623f0e78/image-png/image.png)

Dear reviwer, I did not record my ALiExpress experience. I hope you understand the time of pain and suffering one endures online shopping (on a budget).

Timelapse: https://lapse.hackclub.com/timelapse/4ew0n_0_Qt1L

**Total time spent: 1h 30m**

# December 26, 2026: Paperwork, upping standards
<!-- fabricate:entry 7829 -->

Today I did paperwork, by creating a Github repository for my project and attaching a readme. I followed the readme of my friend @VincentChen18's starbie project, sorting it into headers.

![](https://fabricate.hackclub-assets.com/98d92354c2b4aa212cb9d63d621446c586bdcc63e651497206bc6bc68a686800/image-png/image.png)

I also wrote my BOM.csv and looked at JLCPCB costs, which were under 5 dollars. If I budget just right, I could completely cover the JLCPCB costs within my $50 grant.

Timelapse: https://lapse.hackclub.com/timelapse/mDwNqX-NGLxr

**Total time spent: 30m**

# December 28, 2026: Finalised PCB
<!-- fabricate:entry 8186 -->

After giving up on drawing something for the backlighting LED (Furina iykyk), I instead decided to use the old Windows 11 shell emoji, due to a school standing tradition of my incognito identity as 'mrmollusc'. I also added a bulk capacitor to my 5V line since 7 neopixels on full draw would crash my board. 

![](https://fabricate.hackclub-assets.com/768f96a410565b5b2ef6ba56f3d1d540acd895ee5f81f842011562c4a2f521a8/image-png/Screenshot%202026-12-28%20175815.png)
In the image, the red is NEGATIVE meaning that black soldermask will not be applied, allowing light to show through the amber FR-4 PCB material. The white ring is silkscreen and the dull green is GND pour.

The blue pads in the image below are for manually soldering and wiring a neopixel to work as a backlight for the soldermask area, since factory manufacture is not supported.

Final Traces:

![](https://fabricate.hackclub-assets.com/cc3798f5cf991b1d2ff50764c3f2d1ee1112919e8dc57930c25b7183a4f4f891/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/9CMZxK5eUXTD

**Total time spent: 1h**

# December 31, 2026: README making (29/12)
<!-- fabricate:entry 8607 -->

I wrote my README, following examples set by the tier 4 macropad example and my friend's Starbie repository for HalfLife. I added sorted files (schematic, PCB, images, gerbers).

Timelapse: https://lapse.hackclub.com/timelapse/x5MwvIxyGe0f

**Total time spent: 1h**

# December 31, 2026 (entry 2): CADding enclosure and protoype v4
<!-- fabricate:entry 8609 -->

I used onshape to make a simple rectangular box for my macropad. After modelling all 6 sides with 1.5mm thick walls, I wanted the top surface to be detachable. However, if I used 14mm cutouts for my keyswitches, the board would be impossible to take off. This left me with a dilemma of whether to increase the size of the cutouts, which would make all switches unstable. Instead, I decided to overhaul the entire key design by including hotswap sockets for the mechanical keyswitches. This way, all keys could stay secure, I could remove the mechanical keys and magnetic keys whenever, and the top surface would be able to be taken off. I got the footprints from KiCAD official library plugin and updated my cart and JLCPCB orders. Thanks to some sort of sale, my AliExpress cart decreased in price, allowing my to fit in a keypuller and the hotswap sockets within my 50 USB budget.

Here are the updated images
![](https://fabricate.hackclub-assets.com/258e4fd2319237ae4c60347159e8318cdad6ba521ba56c08ed58d08056ab284b/image-png/3D_KiCAD_Back.png)
![](https://fabricate.hackclub-assets.com/4cd79bfbb27c2e26b18bb5a9331894c68bf5281861cc1a7d995d8a8e4dfd2efb/image-png/3D_KiCAD_Front.png)
![](https://fabricate.hackclub-assets.com/35ce01ec3bed9d427bbe654b77734545f8cf7163b09635f9d70d433ed1ac40c1/image-png/KiCAD_PCB.png)

Timelapse: https://lapse.hackclub.com/timelapse/oJI5-rabIvOh
Timelapse: https://lapse.hackclub.com/timelapse/gp6c3q1zAirv

**Total time spent: 2h**
