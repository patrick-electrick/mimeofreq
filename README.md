# Mimeofreq v1.0

![banner](./assets/graphics/banner.png)

## Brief Overview
Mimeofreq is a digital delay + phaser combination guitar pedal driven by the Daisy Seed audio development module. It has various effect-blending controls, adjustable signal chain routing and aggressive noise attenuation, allowing you to create a vast array of surreal soundscapes.
* 5 knobs (mix/feedback/time/rate/depth).
* 1 signal chain toggle switch (phaser-into-delay; delay-into-phaser).
* 2 effect enabling foot switches, made to be spaced out in a 1590BB enclosure.
* 2nd-order Sallen-Key low-pass filter input/output stages for anti-aliasing and post-codec noise attenuation (Butterworth/Bessel configurable).
* +/- 3.52 dB gain staging to make greater use of ADC dynamic range.

<p align="center">
    <img src="./assets/photos/pcba_v1.0.png" width=50% height=50%>
</p>

## Technical Breakdown
Mimeofreq is designed for use with the Daisy Seed family of audio development modules, which apply the STM32H750 line of MCUs.

The delay effect and control firmware is programmed directly in C++ using the [libDaisy](https://github.com/daisyaudio/libDaisy) library. The phaser effect is designed in Plugdata (a fork of Pure Data) and compiled into C++ using the [Heavy Compiler Collection (hvcc)](https://github.com/Wasted-Audio/hvcc).

The input/output stages that surround the Daisy Seed module address noise issues encountered with certain Seed revisions, such as the Rev7. 
* The input anti-aliasing stage ideally has a cutoff frequency of ~19.8 kHz and a gain factor of 1.5 (+3.52 dB).
* The output post-codec noise attenuation stage ideally has a cutoff frequency of ~19.9 kHz and a gain factor of 0.667 (-3.52 dB), designed to remove the "hissing" noise from the PCM3060 audio codec.
* MCP6022 op amps are utilized, supplied directly by the Seed's on-board LDO.

These stages are constructed with NP0/C0G or film capacitors in the audio signal path and X7R or electrolytic capacitors for all other regions (bulk, bypass, decoupling).

The PCB is 60mm x 60mm, 2 layers, and follows JLCPCB design rules. It is meant for use in a 1590BB enclosure, with jacks mounted on top face. Layout is similar in style to PedalPCB's Terrarium platform.

Mimeofreq is powered using a 9V DC center-negative supply.

## Additional Notes
* PCB disclaimers:
    * C5 and C6 label positions are mistakenly swapped. Please solder a 470 pF capacitor for label "C5" and a 1 nF capacitor for label "C6".
    * LED labels are on the F.Silk layer instead of B.Silk, which may lead you to soldering the LEDs facing the wrong side. Solder the LEDs so that their face is up on the side opposite to the footprint.
    * Potentiometers are slightly too close on the v1.0 PCB. You may need to bend the lower pair of pots' pins up by roughly a 10° angle.
* The above will be fixed in release v1.1.

## License
All software for this project is licensed under GNU GPLv3. See LICENSE.md for more information.