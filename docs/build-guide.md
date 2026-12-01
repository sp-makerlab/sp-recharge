# Build walkthrough

[Overview](../README.md) · [Gallery](gallery.md)

The [3MF](../models/RechargeAdapter.3mf) contains the three printed parts. Their dimensions are on the [model page](../models/README.md).

<img src="../assets/images/17-exploded-cad-view.png" alt="Exploded CAD view of the printed parts around the original battery box" width="760">

## 1. Remove the AA cells

Remove the three AA cells before fitting the insert. Keep the original switch and timer board inside the enclosed end of the box. Turning on the switch starts the six-hour timer.

<img src="../assets/images/20-original-timer-controller-pcb.png" alt="Timer controller PCB exposed inside the original control box" width="480">

## 2. Prepare the dummy battery insert

I bent the tips of DuPont jumper wires to touch the battery box's existing contacts. The dummy battery insert holds them in place, so the original contacts need no modification or soldering. A two-pin connector lets me disconnect the module.

<img src="../assets/images/01-original-holder-and-insert.jpg" alt="Original battery box beside the dummy battery insert with DuPont wires" width="640">

<img src="../assets/images/02-contact-tip-detail.jpg" alt="Bent DuPont pin tip at the end of the insert" width="640">

## 3. Fit the dummy battery insert

Seat the insert between the battery-compartment dividers. The raised plus and minus marks show its orientation. Check that the tips meet the contacts and the leads sit clear of the springs.

<img src="../assets/images/03-insert-polarity-markings.jpg" alt="Insert fitted in the battery box with polarity marks visible" width="640">

Keep power disconnected while checking the fit. Confirm the battery box's positive and negative supply contacts with a meter before connecting the module.

## 4. Fit the module and frame

Fit the module into the printed carrier and the carrier into the frame. I added brass threaded inserts for easier assembly and because I enjoy installing them.

<img src="../assets/images/04-enclosure-parts-and-module.jpg" alt="Frame with threaded inserts, carrier, and power module before assembly" width="760">

I used the 5 V LX-2BUPS, with two 18650 holders and USB-C charging. [Buy the module on AliExpress](https://www.aliexpress.com/item/1005009864874228.html).

<img src="../assets/images/05-module-carrier-and-holder.jpg" alt="Module in its carrier beside the battery box" width="560">

<img src="../assets/images/18-lx-2bups-module.png" alt="Module viewed from the two-cell holder side" width="560">

## 5. Connect the leads

Join the two-pin connector inside the AA compartment and tuck the wires beside the insert.

<img src="../assets/images/08-connector-and-internal-routing.jpg" alt="Connected leads tucked inside the battery compartment" width="560">

Check the module's output voltage and connector polarity before powering the lights. Connect positive to the controller's positive supply contact and negative to negative. Keep exposed wire clear of other contacts, and close the housing without pinching the leads.

## 6. Fasten the housing

The four black M2 socket-head screws fit the four M2 brass inserts in the frame. I reused the shorter silver screw from the original battery door. I still need to record the screw lengths and insert outside dimensions.

<img src="../assets/images/06-fasteners.jpg" alt="Four M2 screws beside the reused battery-door screw" width="640">

Fit the original box against the printed housing and fasten the corners. Keep the switch and string-light lead accessible.

<img src="../assets/images/09-enclosure-assembly.jpg" alt="Original box against the printed housing with corner screws ready to tighten" width="720">

## Runtime estimates and measurements

The [PPK2 session](../README.md#estimated-runtime) records 45.03 mA average and 45.66 mA maximum over one minute with a 5 V feed. I still need the original capture and the exact connection point. The [runtime estimates](../README.md#estimated-runtime) use that reading to compare AA alkaline, NiCd, NiMH, and two 2800 mAh 18650 cells.

Three alkaline AA cells supply 4.5 V nominal, while three NiCd or NiMH cells supply 3.6 V nominal. This module outputs 5 V. The controller's voltage tolerance still needs checking. Use the cell arrangement and charging input specified for the actual module.


