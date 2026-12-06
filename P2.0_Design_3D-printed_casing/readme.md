# Design Workshop P2.0 - Design your own casing (3D-print)


## Workshop outline

Now you have tested assembling a LED charm you can design a similar casing yourself. Keep the same CR2032 battery and RGB LED diode to keep things simple. Start from scratch or reuse previous model.

**Example:** Step by step video of how the pentagon from the A1 workshop was designed [youtube.com/watch?v=0O7VjoepDiM](https://www.youtube.com/watch?v=0O7VjoepDiM)

### Design Questions to think about during the workshop:

(I) How should the product appear to the user (light, shape, behaviour)?

(V) How should the light, battery and controller stay together?


## Equipment

- A free CAD software like [CADRS](https://www.cadrs.net/)

- CR2032 Battery (3.2x20mm) and RGB LED diode (6mm) to take measurements (and test to assembly)

- Ruler / Caliper to measure

- 3D printer for testing the design (direct or later)

- 3D printer fillament colorless and transparent



## Preparations

**Design**
- Download [CADRS](https://www.cadrs.net/) or [use direct in the browser](https://cadrs.net/app/) (no account required)

**Manufacturing**

- Test slice the desgn from [workshop A1](../A1_Assemble_LED_charm/
readme.md) in a Slicer software suitable for your 3D-printer

- Test print the desgn from [workshop A1](../A1_Assemble_LED_charm/readme.md) design to ensure 3D-printer works for this design




## Instructions

The Casing needs to fit a Battery CR2032 (20mm x 3.2mm) and a RGB LED (6 mm diameter) so use that as the primary. 

STEP file for battery and LED can be downloaded her for use in CAD: [Battery_CR2032_and_LED.step](Battery_CR2032_and_LED.step)


![CR2032 and LED dimensions](Battery_CR2032_and_LED.png)


1. Import [LED-charm-base_N0.8_v16.step](../A1_Assemble_LED_charm//manufacturing_files_3D-printer/LED-charm-base_N0.8_v16.step) and [LED-charm-top_N0.8_v16.step](../A1_Assemble_LED_charm//manufacturing_files_3D-printer/LED-charm-top_N0.8_v16.step) to a CAD software to explore the design and potentially modify to your liking

2. Try designing from scratch as a pentagon, or a different shape of your liking.
![Example design from Onshape](Parmetric-CAD-design-steps-of-LED-Charm-v2-in-Onshape.gif)

3. Export 3D stl files that the 3D printer Slicer software can import

4. Slice the 3D files and print on 3D-printer (Use [Cura](https://ultimaker.com/software/ultimaker-cura/) or similar)
![Slicer preview of LED Charm](../A1_Assemble_LED_charm/manufacturing_files_3D-printer/LED-charm-base_N0.8_v12_slicing_preview_Cura.gif)

5. Assemble with a CR2032 and RGB LED Diode (see [workshop A1](../A1_Assemble_LED_charm/readme.md))











