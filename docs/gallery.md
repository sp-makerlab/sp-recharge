## Original lights

[<img src="../assets/images/15-ikea-product-reference.jpg" alt="IKEA product-page screenshot supplied with the project" width="360">](../assets/images/15-ikea-product-reference.jpg)

# Gallery

[Overview](../README.md) · [Build guide](build-guide.md)

Click a photo for the full-size version.

|  |  |  |
| --- | --- | --- |
| <img src="../assets/images/01-original-holder-and-insert.jpg" alt="Original battery box beside the dummy battery insert with DuPont wires" width="260"><br>  <br>**01\. Battery box and insert** | <img src="../assets/images/02-contact-tip-detail.jpg" alt="Back of the insert with bent DuPont pins" width="260"><br>  <br>**02\. Backside and DuPont pins** | <img src="../assets/images/03-insert-polarity-markings.jpg" alt="Raised plus and minus marks on the fitted insert" width="260"><br>  <br>**03\. Polarity marks** |

|  |  |  |
| --- | --- | --- |
| <img src="../assets/images/04-enclosure-parts-and-module.jpg" alt="Frame, carrier, and LX-2BUPS module" width="260"><br>  <br>**04\. Parts before assembly** | <img src="../assets/images/05-module-carrier-and-holder.jpg" alt="Module fitted in the carrier beside the battery box" width="260"><br>  <br>**05\. Module and carrier** | <img src="../assets/images/06-fasteners.jpg" alt="Four M2 screws beside the original battery-door screw" width="260"><br>  <br>**06\. M2 screws and original door screw** |

|  |  |  |
| --- | --- | --- |
| <img src="../assets/images/07-frame-and-threaded-inserts.jpg" alt="Printed frame with M2 screws and four brass inserts" width="260"><br>  <br>**07\. M2 threaded inserts** | <img src="../assets/images/08-connector-and-internal-routing.jpg" alt="Two-pin connector and wires inside the AA compartment" width="260"><br>  <br>**08\. Connected leads** | <img src="../assets/images/09-enclosure-assembly.jpg" alt="Original battery box fitted against the printed housing" width="260"><br>  <br>**09\. Housing assembly** |

Photo 06 shows four M2 screws for the brass inserts and the reused silver battery-door screw. The bent DuPont pins in photo 02 touch the original battery contacts without modifying or soldering them.

## CAD and print layout

<img src="../assets/images/16-print-layout.png" alt="Print layout showing the frame, module carrier, and dummy battery insert" width="760">

The plate layout from [RechargeAdapter.3mf](../models/RechargeAdapter.3mf).

<img src="../assets/images/17-exploded-cad-view.png" alt="Exploded view of the printed parts around the battery box" width="760">

The CAD view includes the frame, carrier, and dummy battery insert. The original battery box is reference geometry.

<img src="../assets/images/22-finished-retrofit.jpg" alt="Finished rechargeable STRÅLA assembly on a shelf" width="640">

The finished assembly has a low profile, with the batteries accessible for quick swaps. The LX-2BUPS module's USB-C port is on the other side for charging from a portable power bank.

## Power module

<img src="../assets/images/18-lx-2bups-module.png" alt="LX-2BUPS module with two 18650 holders and USB-C input" width="560">

I used the 5 V version of this [LX-2BUPS module](https://www.aliexpress.com/item/1005009864874228.html).

### Module schematic

<img src="../assets/images/LX-2BUPS-edde9c4b.png" alt="LX-2BUPS schematic redraw with USB input, charger, battery protection, bypass switch, and boost converter" width="1000">

This redraw shows the module's USB input, charger, battery protection, bypass switch, and boost converter. The feedback resistors shown give a 12.52 V example; my retrofit uses the 5 V version.

## Original timer controller

[<img src="../assets/images/20-original-timer-controller-pcb.png" alt="Original STRÅLA controller board inside the control box" width="480">](../assets/images/20-original-timer-controller-pcb.png)

This board sits inside the control box and starts the six-hour timer when the switch is turned on. I kept it and the original switch.

