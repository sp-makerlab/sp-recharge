# SP ReCharge

Rechargeable IKEA STRÅLA string lights by [SP MakerLab](https://github.com/sp-makerlab).

<p align="center">
  <img src="assets/images/19-aa-to-18650-illustration.png" alt="AA to rechargeable 18650 retrofit" width="640">
  <br><br>
  <a href="docs/build-guide.md"><img src="assets/images/build-solid.svg" alt="Build guide" height="40"></a>
  &nbsp;
  <a href="docs/gallery.md"><img src="assets/images/gallery-solid.svg" alt="Photo gallery" height="40"></a>
</p>

## Why I built it

I built this to make the lights easier to live with. Rechargeable 18650 cells replace the AAs, a regulated 5 V supply prevents gradual dimming, and USB-C lets me top up from a power bank without turning the lights off.

I designed and 3D-printed custom adapters to make this a reversible retrofit. They fit the original battery box and use its existing contacts, without cutting or soldering to the product. The retrofit is fully reversible—remove the adapters and reinstall AA batteries to return to the original setup.

## The lights and built-in timer

[STRÅLA](https://www.ikea.com/ca/en/p/strala-led-string-lights-battery-operated-micro-60633245/) uses three AA cells and a built-in timer that repeats six hours on and 18 hours off. I kept the original circuit and switch.

| Original lights | Timer circuit inside the battery box |
| --- | --- |
| <img src="assets/images/15-ikea-product-reference.jpg" alt="Original IKEA STRÅLA lights" width="220"> | <img src="assets/images/20-original-timer-controller-pcb.png" alt="Original six-hour timer circuit" width="260"> |

## Estimated runtime

My PPK2 sessions recorded 45.03 mA at 5 V, or about 0.225 W. At that current, a 2500 mAh AA set would give `2500 / 45.03 = 55.5 hours`. Two 2800 mAh 18650 cells store `2 × 2.8 × 3.7 = 20.72 Wh`, giving `20.72 × (80–90%) / 0.225 ≈ 74–83 hours`.

| Battery supply | Continuous use | Six hours per day |
| --- | --- | --- |
| 3 AA alkaline, assumed 2500 mAh | 55.5 h | 9.3 days |
| 3 AA NiMH, 2000–2500 mAh | 44.4–55.5 h | 7.4–9.3 days |
| 2 × 2800 mAh 18650, 80–90% overall efficiency | 74–83 h | 12.3–13.8 days |

These estimates use nominal capacity and assume the same current for AA cells. The 18650 estimate includes conversion loss but no separate idle allowance. The days assume negligible timer-off drain. I still need to run longer measures of runtime and brightness.

## Brightness between charges

The regulated supply trades some conversion loss for a steadier output. The graph below compares expected brightness trends and calculated runtimes.

<img src="assets/images/21-brightness-and-runtime.png" alt="Schematic brightness trends and calculated AA versus 18650 runtimes" width="900">

The curves illustrate how brightness could change, with each supply starting at its own 100%. The bars show calculated runtime. [Panasonic](https://www.panasonic.com/global/energy/products/eneloop/en/lineup/eneloop.html) explains the alkaline and NiMH discharge trends.

## Dummy battery insert

The bent DuPont pins touch the battery box's original contacts without modifying or soldering them. A two-pin connector joins the printed insert to the module.

<table>
<tr><th>Battery box and insert</th><th>Backside and bent DuPont pins</th></tr>
<tr><td><img src="assets/images/01-original-holder-and-insert.jpg" alt="Battery box beside the dummy battery insert" width="320"></td><td><img src="assets/images/02-contact-tip-detail.jpg" alt="Backside of the insert with bent DuPont wire pins" width="440"></td></tr>
<tr><th colspan="2">Insert in place</th></tr>
<tr><td colspan="2"><img src="assets/images/03-insert-polarity-markings.jpg" alt="Dummy battery insert in place in the original battery box" width="900"><p>Power delivery without altering original battery box</p></td></tr>
</table>

## Module and printed housing

The [LX-2BUPS 5 V module](https://www.aliexpress.com/item/1005009864874228.html) holds two 18650 cells and charges through USB-C.

<table>
<tr><th>Power module</th><th>Assembly Sandwich</th></tr>
<tr><td><img src="assets/images/18-lx-2bups-module.png" alt="Two-cell LX-2BUPS module" width="300"></td><td><img src="assets/images/17-exploded-cad-view.png" alt="Assembly Sandwich, exploded CAD view of the printed parts around the original battery box" width="420"></td></tr>
<tr><th colspan="2">Finished retrofit</th></tr>
<tr><td colspan="2"><img src="assets/images/22-finished-retrofit.jpg" alt="Finished rechargeable STRÅLA assembly on a shelf" width="900"></td></tr>
</table>

The [3MF](models/RechargeAdapter.3mf) contains the insert, module carrier, and outer frame. Four M2 screws fit M2 brass inserts. I used the inserts for easy assembly and because I enjoy installing them. I reused the original battery-door screw.

[Build photo gallery](docs/gallery.md)
