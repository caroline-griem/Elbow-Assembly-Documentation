# Elbow

## Overview

The elbow is a complex pulley system. Testing shows it takes one person approximately 2 hours to assemble for the first time. The elbow is driven by a single motor.

## Materials

Quantity refers to number of items, not orders. For example, if 10 widgets are needed but they come in packs of 5, the quantity listed is still 10.

| Quantity | Item                                                                     |
| -------- | ------------------------------------------------------------------------ |
| 1        | [DYNAMIXEL XL430-W250-T](https://www.robotis.us/dynamixel-xl430-w250-t/) |
| 10       | [5x17x8mm Pulleys](https://www.amazon.com/dp/B0D4LCNJST)                 |
| 6        | [8x16x5mm Bearings](https://www.amazon.com/dp/B082PQ3SC4)                |
| <100ft   | [1.1mm Kevlar Cabling](https://www.amazon.com/dp/B07XB8788R)             |
| Misc.    | M4, M5 Screws TODO: More details                                         |
| —        | Rigid filament^1^ TODO:                                                       |
| —        | 3D printer(s)^2^                                                         |

1. We used Polymax PLA, and recommend a ductile filament.
2. We used a Bambulab A1 with AMS for most printing and a Prusa MK3 for TPU printing, though an A1 alone would be sufficient.

## 3D Printing Instructions

| Part                            | Quantity | Strength | Notes    |
| ------------------------------- | -------- | -------- | -------- |
| BearingAlignmentTool.3mf        | 1        | Low      | Optional |
| BicepBalanceBranch.3mf          | 1        | High     |          |
| BicepDynamixelBranch.3mf        | 1        | High     |          |
| CableClampBox.3mf               | 1        | Max      |          |
| CentralPin.3mf                  | 1        | Max      | 1        |
| CentralPinSpacer.3mf            | 1        | Low      |          |
| CrossBodyPlates.3mf             | 1        | Mid      |          |
| Forearm.3mf                     | 1        | Mid      |          |
| ForearmPulleyPins.3mf           | 1        | Max      |          |
| ForearmPulleyPinSpacers.3mf     | 1        | Low      |          |
| LargePulleyWheel.3mf            | 4        | High     | 2        |
| LowerArmConnector.3mf           | 1        | Mid      |          |
| Shaft.3mf                       | 1        | Max      |          |
| Spool.3mf                       | 1        | High     |          |
| UpperArmConnectorAttachment.3mf | 1        | Mid      |          |

1. The central pin print may be replaced with an 8x82mm (or longer) threaded rod with nuts on both ends if greater strength is desired.
2. Recommended to print with support for PLA and supports in order to make support removal easier.

Print with supports as recommended by your slicer. For the LargePulleyWheel.3mf prints, use "Support for PLA" if available. Without this, it may be difficult to remove supports cleanly.

Strength recommendation guidelines:
Print settings may vary based on printer and filament.

- For low strength parts, we recommend at least 2 perimeters, 10% infill. Used for spacers
- For mid strength parts, we recommend at least 3 perimeters, 20% infill. Used for large parts with distributed stresses
- For high strength parts, we recommend at least 4 perimeters, 40% infill. Used for parts with concentrated stresses.
- For max strength parts, we recommend setting perimeters at max for effective 100% infill. Used for pins and shafts. with shear stresses against layer lines.

## Assembly

Generally, refer to the Fusion360 design for part orientation and placement when assembling, since the f3z file includes not just the printed parts but also the bearings and pulleys in their correct positions.

First, remove all supports from printed parts. Ensure the large printed pulleys do not have at most slight marring around their edges. Then, press a bearing into the center of each large pulley. Use the BearingAlignmentTool.3mf to help press the bearings in straight if needed by putting the pulley sideways on top of the alignment tool and pressing the bearing in from above. The alignment tool simply ensures the bearing is centered in the pulley, since the center of the pulley is thinner than the edges.

1. Slide the [Bicep Dynamixel Branch](./print_files/BicepDynamixelBranch.3mf) onto the [Upper Arm Connector Attachment](./print_files/UpperArmConnectorAttachment.3mf) as shown in the Fusion360 design. Install it with two M4x16 screws.
1. Place the two cross-body plates into their slots on the Bicep Dynamixel Branch, aligning the dovetail features. Insert the dynamixel XL430-W250-T into the slot on the Bicep Dynamixel Branch. This should hold the cross-body plates in place.
1. Attach the [Shaft](./print_files/Shaft.3mf) to the dynamixel motor horn by attaching the base to the dynamixel horn with the screws provided with the motor. Ensure the shaft is fully seated on the horn. One of the shaft halves will attach to the other branch later.
1. Slide the [Spool](./print_files/Spool.3mf) onto the shaft.
1. Place the other half of the shaft into the spool.
1. Insert the two [Forearm Pulley Pins](./print_files/ForearmPulleyPins.3mf) into the holes on either side of the Bicep Dynamixel Branch. Alternate spacers and pulleys as shown in the Fusion360 design, ensuring the pulleys can spin freely on the pins. The pulleys on the pin should align with the holes in the cross-body plates.
1. Insert 2 bearing onto the [Bicep Balance Branch](./print_files/BicepBalanceBranch.3mf) into the circular slots.
1. Insert 1 bearing into the Bicep Dynamixel Branch into the circular slot.
1. Assemble the forearm by screwing the side plates onto the upper threaded connector with M4x16 screws as shown in the Fusion360 design.
1. Through the Forearm, insert a small central pin spacer, four Large Pulley Wheels separated with large central pin spacers, and a final small central pin spacer onto the [Central Pin](./print_files/CentralPin.3mf). Do this by sliding the central pin further through the forearm as you add each piece. You can use a clamp to push the central pin through if friction becomes a problem.
1. Slide the Bicep Balance Branch onto the other side, aligning it with the upper arm connector attachment, cross-body plates, shaft, pulley pins and central pin. If needed, secure it with M4x16 screws into the upper arm connector attachment. This is difficult to do given the tight space, and is not needed if the fit is tight enough.
1. Install four pulleys into the forearm as shown in the Fusion360 design.
1. Install two pulleys onto the cross-body plates as shown in the Fusion360 design.

### Kevlar Cable Routing

It is recommended to use duct tape on the outside of the bicep branches to fix the forearm in place so that it does not pivot relative to the bicep branches while routing the cabling. This avoids changing the tension on the cabling while working.

It is highly recommended to understand [how the mechanism works](https://www.youtube.com/watch?v=utDagouxM5U) before attempting to route the cabling; it will help with positioning and understanding how the cabling should move.

1. Cut a long length of Kevlar cabling to thread through the elbow pulley system. It is better to have too much than too little, since excess can be trimmed later.
1. Start by winding a length of kevlar around the spool on one side and securing it with glue. Make sure you have enough length to route through the entire elbow mechanism.
1. We will do the routing for the cabling that is closer to the bicep balance branch. The cable should come over the top of the spool and then go down into the outermost channel of the large pulley closest to the bicep balance branch side.
1. The cable should then go through the pulley until it exits on the other side of the forearm's curved section. It is easier to guide it by creating a makeshift duct tape aglet and using a crochet needle for working in small spaces.
1. Guide it through the guide holes onto the small metal pulley, reversing it back onto the next large pulley, again in the channel closest to the bicep balance branch.
1. When it exits on the other side, guide it through the guide hole on the cross-body plate. Use the small metal pulley on the spacer pin to keep it aligned.
1. Wrap it around the small metal pulley on the cross-body plate, then back through the other guide hole and onto the next large pulley, again in the channel closest to the bicep balance branch.
1. **maintaining tension on the cable**, position the elbow so it is at the position where this cable is most extended and the cable we are going to add is least extended. This will facilitate adding the other side of cabling.
1. Repeat the process for the first time the cable went this direction, going through the channel to the other side of the forearm, through the small metal pulley, and back through the final large pulley. Thread it through the small hole on the bicep dynamixel branch and secure it (recommended to use the cable termination box, but you may fix it in place however you like).
1. Repeat the entire process for the second cable, this time using the other direction on the spool, a different channel on each large pulley (the one closer to the dynamixel branch), and reversing the order of the pulleys on the other cross-body plates. Terminate it by threading it through the other small hole on the bicep dynamixel branch and then securing it.
