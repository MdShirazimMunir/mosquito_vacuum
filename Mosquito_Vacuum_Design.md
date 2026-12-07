---
title: "Handheld Mosquito Vacuum"
subtitle: "Prototype design and validation plan"
date: "7 December 2026"
lang: en
---

## 1. Design brief and decisions

This project explores a low-cost handheld aspirator for collecting resting mosquitoes at close range. The design uses a nominal 4-inch pipe, a 12 V brushless fan and a removable acrylic collection chamber. The goals are at least **one hour of continuous battery operation** and a **full recharge in two hours or less**. The first assembled airflow target is **10–15 CFM** through a **35 mm inside-diameter nozzle**. These are design targets. No prototype measurements or capture results are available.

| Item | Decision |
|:---|:---|
| Fan | **Selected — DeepCool XFAN 80.** 80 × 80 × 25 mm, 12 V DC, 0.08 A nominal, 0.96 W, 21.8 CFM maximum free-air flow. [DeepCool datasheet][1] |
| Battery protection | **Selected — HX-3S-FL25A-A**, balancing version. Confirm the shipped revision and fitted thickness. [Famous Electronics BD][2], [Lichee specifications][3] |
| Battery cells | **Selected in discussion — three Sanford 18650 cells**, each labeled 3.7 V / 7,000 mAh. Usable capacity and allowable charge current remain unverified. [Retail label][4], [Robo Orion capacity report][5], [Robotech BD capacity report][6] |
| Charger | **Open.** IP2326 remains under consideration. IP2368 and a 12.6 V / 1.5 A CC/CV wall charger are alternatives. [IP2326 datasheet][7], [IP2368 datasheet][8], [Quawin specifications][9] |

## 2. Housing, fan fit and airflow

Measure the actual bore and coupler before cutting. A nominal 4-inch Schedule 40 PVC example has a **102.3 mm bore**. The full square envelope of the 80 mm fan has a **113.1 mm diagonal**. Use a sealed round-to-square rear adapter with the fan enclosed and guarded. A 120 mm fan requires a wider housing even across its flat sides. If the fan must sit wholly inside the straight pipe, a round-frame fan must clear the measured bore. [Charlotte Pipe dimensional catalog][10]

**Air path** · Nozzle → removable acrylic collection chamber → large-area insect mesh → fan → guarded exhaust.

Place the acrylic chamber upstream of the fan and seal its joints so the nozzle is the primary inlet. Fit a removable cap or shutter so specimens stay in the chamber when the fan stops. Keep the mesh area large and leave room for cleaning. The Prokopack paper describes a comparable fan-and-collection-cup arrangement for resting mosquitoes. Published measurements show that inlet airspeed falls rapidly with distance. [Prokopack paper][11], [distance measurements][12]

At a circular **35 mm** opening the area is **0.000962 m²**. **10–15 CFM** is approximately **0.00472–0.00708 m³/s**, giving **4.9–7.4 m/s** average velocity at the opening. Estimate assembled flow as **CFM = 2,119 × nozzle area (m²) × mean velocity (m/s)**. Measure several representative points across the mouth with the nozzle, chamber, and mesh in place. A fan’s free-air CFM is rated near zero static pressure. The actual operating flow depends on the pressure drop through the whole assembly. The pickup target comes from prototype sizing and needs testing at the intended standoff distance. [Example fan pressure–flow curve][13], [aspiration study][14]

### Fan shortlist and sourcing

Historical listing prices from the design discussion are for comparison. Check price, stock, and delivery before ordering.

| Fan and source | Listed price | Rating and role |
|:---|---:|:---|
| [DeepCool XFAN 80 — Premier Computer][15] | BDT 175 | **Selected.** 21.8 CFM free air. Compact starting point with a published rating. [Manufacturer][1] |
| [Robo Orion RBO-1183][16] | BDT 65 | Cheapest 80 mm test option. No published CFM in the listing. |
| [Robotics Bangladesh RBD-4548][17] | BDT 110 | Earlier budget recommendation. 80 mm, 0.25 A per listing body, with no published CFM. |
| [DeepCool XFAN 120 — Star Tech][18] | BDT 400 | 43.56 CFM free air. Needs a wider rear housing. |
| [DeepCool FD12 — Star Tech][19] | BDT 1,300 | 64.2 CFM free air, maximum static pressure about 24 Pa. Needs a wider housing. [Manufacturer][20] |
| [Delta AFB0812SH — DigiKey][21] | Quote | Compact upgrade candidate. 46.6 CFM free air, about 66.5 Pa maximum static pressure, and 4.08 W rated draw. Check import cost and availability. [Manufacturer][22] |

## 3. Electrical architecture and battery protection

First check airflow with a regulated **12 V DC bench supply** or adapter rated at least **1 A**. For the handheld build, a regulated 12 V buck-boost converter keeps suction more consistent as the pack voltage changes. The XFAN 80 manufacturer gives an operating range of **10.8–13.2 V**. Choose a converter that works over the actual pack voltage range and verify its 12 V output before connecting the fan. [DeepCool][1], [Pololu buck-boost example][23]

- **Cell connections.** Connect the 3S pack and its two cell junctions to the board’s marked `B−`, `B1`, `B2`, and `B+` pads using the exact board diagram. Check polarity and the cumulative cell-tap voltages before powering the board.
- **Run branch.** Take power from the protected `P+` and `P−` port. Put an inline fuse close to the pack on the positive load branch, then a DC-rated switch, the 12 V buck-boost converter, and the fan. Select fuse and wiring ratings for the actual load and startup current. Keep the battery and electronics in an insulated compartment outside the collection airflow.
- **Charge branch.** Connect a dedicated **3S 12.6 V CC/CV lithium-ion charger** to the shared `P+` and `P−` port. The fan switch controls the load branch only. Charge with the fan off. Use the cell or pack maker’s charge-current limit and normal discharge limit. BMS trip thresholds serve as backup protection. [HX-3S-FL25A-A connection guide][24], [example 4.20 V cell datasheet][25]

### Why the selected BMS changed

The **HX-3S-03** is **30 × 30 × 2.8 mm** and rated **6–8 A operating current**. That easily covers the chosen fan. MakersBD showed no customer reviews, and neither MakersBD nor HackSpark specified balancing for that model. It could still serve as the protection board if a compatible 3S balancer were provided separately. A local example discussed was the Robo Orion RBO-1315. [MakersBD][26], [HackSpark][27], [Robo Orion balancer][28]

The selected **HX-3S-FL25A-A** combines protection and balancing in one board when the balancing revision is supplied. Famous Electronics advertises the balance version at **BDT 145** and gives a **56 × 45 × 1.2 mm** size. Lichee lists **56 × 45 × 4.0 mm** and **45 mA balancing current**. Allow at least 4 mm plus wiring and insulation, and verify the actual board. The Famous Electronics listing did not provide a balancing-current figure or written customer reviews. The slimmer BatterySpace PCM-LI3S8A was discussed as a documented **53.3 × 17.2 × 5 mm**, **42 mA nominal** reference. Bangladesh availability was unverified. [Famous Electronics BD][2], [Lichee][3], [BatterySpace][29]

## 4. Battery sizing and the Sanford label

Three cells in series give **11.1 V nominal** using the labeled 3.7 V per cell, and **12.6 V full** for standard 4.20 V cells. The pack’s amp-hour capacity is approximately that of the weakest cell. It does not add across series cells.

The Sanford **7,000 mAh** figure is a printed label. Robo Orion reports about **2,000 mAh** in its own testing and Robotech BD lists approximately **1,100 mAh** for similarly labeled cells. These are seller figures for their stock. The capacity and allowable charge current of the selected cells still need verification. Use a matched, traceable set of cells or a factory-assembled pack with a published charge limit. If keeping the Sanford cells, establish the manufacturer’s safe limits before charging or capacity testing them. The 25 A BMS rating and seller capacity reports cannot establish a safe 1.5 A charge rate. [Sanford listings and capacity reports][4], [Robo Orion][5], [Robotech BD][6], [example traceable datasheet][25]

At the XFAN 80’s rated **0.96 W** and an assumed **85%** regulator efficiency, one hour takes about **1.13 Wh** from the pack, excluding any extra electronics. The earlier **1,500 mAh protected pack** was a sizing suggestion. It stores about **16.7 Wh nominal** at 11.1 V. Even the optional 4.08 W Delta fan would need about **4.8 Wh** in one hour at the same efficiency. Actual runtime depends on usable pack capacity, converter losses, and how long the assembled unit maintains useful airflow. [DeepCool][1], [Delta][22]

## 5. Charger selection

Set the charger to **12.6 V for three 4.20 V cells**. The 12.6–13 V ranges quoted in some BMS listings are board descriptions. Use the cell maker’s specified charge voltage. At 12.6 V, 1.5 A represents **18.9 W on the battery side**, before losses. A full-charge estimate must include the constant-voltage taper. At 1.5 A, restoring 1.5 Ah takes about **one hour at constant current alone**, and restoring a genuine 7 Ah would take about **4.7 hours at constant current alone**. Both are ideal arithmetic bounds for replacing those amounts of charge. [Cell datasheet][25], [TI charging note][30]

| Option | Assessment for this 3S build |
|:---|:---|
| [IP2326 — RobotechShop][31] and [CircuitPoint listing][32] | **Under consideration.** Configure for 3S / 12.6 V. The chip has a 15 W input ceiling, so near 12.6 V it can supply at most about 1.19 A before losses. Built-in balancing applies to 2S. Use the external 3S balancing BMS. The exact CircuitPoint listing could not be verified. [Datasheet][7] |
| [RobotechShop “2 A” Type-C board][33] | The seller lists 2 A at the USB input and **0.74 A at the battery**. Poor fit for a two-hour full recharge of a 1.5 Ah pack. |
| [RoboticsBD RBD-2356 UPS board][34] | Designed for 3.7 V batteries and boosts to a 12 V load output. Incompatible with charging this 3S pack. |
| [IP2368 USB-C PD example][35] | Adjustable board alternative. A supported revision in battery-current mode can be set to 1.5 A nominal with grounded `ISET_MODE` and 7.5 kΩ at `ISET`. With `ISET_MODE` floating, the same resistor selects input power. Confirm the exact board, check the current and CV voltage on a bench, and use a 30 W PD source with a compatible 15 V or 20 V profile. [Datasheet][8], [current setting][36], [board guide][37] |
| [Quawin QW111-015-L][9] | External **100–240 V AC, 12.6 V / 1.5 A CC/CV** option. Specify the 1.5 A version and confirm connector polarity and pack compatibility. Bangladesh stock was unverified. |

## 6. Build and validation plan

| Check | Method and acceptance criterion |
|:---|:---|
| Mechanical fit | Measure the bore, adapter and board clearance. Inspect the chamber seal, mesh, fan guard and shutter. Chamber removes for cleaning and closes for retention. |
| Assembled airflow | Measure nozzle airspeed at several representative points. Compute and record mean velocity and CFM with mesh installed. Design target **10–15 CFM**. Record supply voltage and mesh condition. |
| Pickup and retention | Use a consistent standoff distance and approach, repeat over multiple trials, and report attempts, successful pickups and escapes after shutdown. Start with lightweight inert material when checking air direction and containment. Define capture acceptance before scoring mosquito trials. |
| Runtime | With a fully charged, verified pack, operate continuously for **at least 60 minutes**. Record battery voltage, fan voltage and airflow at the start and end. Check pickup at the intended distance after one hour. |
| Recharge | From the pack’s normal low-voltage operating limit, charge with the fan off. Record charger, actual pack current during CC, temperature and time to normal termination. Goal **≤120 minutes**. Check cell voltages through the proper test points after charging. |

No experimental values are implied by the criteria above. Share the nozzle diameter, fan model, mesh/chamber configuration, battery identification, charger settings and test conditions with any measured results so others can reproduce them.


## 7. Component photographs

These supplier photos help identify the parts. The BMS and charger board layouts can vary by revision. Use the markings and documentation for your actual boards when wiring.

| Selected fan | Selected battery protection board |
|:---|:---|
| ![Black DeepCool XFAN 80 square fan beside its retail box](images/deepcool-xfan-80.jpg) | ![HX-3S-FL25A-A green battery protection board with labeled solder pads](images/hx-3s-fl25a-a.jpg) |
| **DeepCool XFAN 80.** 80 × 80 × 25 mm. [Photo: Computer Mania][38] | **HX-3S-FL25A-A.** Verify that the supplied revision has cell balancing. [Photo: MakerBazar][39] |

| Selected cell type | Charger candidate |
|:---|:---|
| ![Black Sanford flat-top 18650 lithium-ion cell](images/sanford-18650.jpg) | ![Example IP2326 PCB with a USB-C input](images/ip2326-example.jpg) |
| **Sanford 18650.** The capacity printed on the label remains unverified. [Photo: Daraz Bangladesh listing][40] | **IP2326 example.** The charger is still undecided. [Photo: ArtronShop][41] |


[1]: https://www.deepcool.com/products/Cooling/fans/2021/14287.shtml
[2]: https://famouselectronicsbd.com/products/upgrade-3s-25a-bms-11-1v-12-6v-18650-lithium-battery-protection-circuit-board-with-balanced-683945
[3]: https://licheeic.com/products/electronic-module/battery-protection/3s-25a-12v-li-ion-18650-lithium-battery-protection-board/
[4]: https://electronics.com.bd/sanford-3-7v-7000mah-18650-battery
[5]: https://shop.roboorion.com/products/1193-sanford-18650-battery-3-7v-original-robo-orion-bangladesh.html
[6]: https://www.robotechbd.com/product/battery/li-ion/18650-li-ion/7000mah-18650-sanford-3-7v-rechargeable-battery/
[7]: https://datasheet.lcsc.com/datasheet/pdf/925274b0e33bb8cb0aa1e158750a3907.pdf?productCode=C2832094
[8]: https://energo-shop.com/content/files/ip2368-datasheet-70154894.pdf
[9]: https://www.quawintec.com/products/1-5a-12-6V-20W-CC-CV-lithium-ion-battery-charger-for-3s-11-1V-li-ion-battery-pack.html
[10]: https://www.charlottepipe.com/uploads/documents/technical/BR-PK.pdf#page=28
[11]: https://doi.org/10.1603/033.046.0602
[12]: https://www.gamosquito.org/resources/2009Meeting/14Prokopec.pdf#page=7
[13]: https://www.delta-fan.com/Download/Spec/AFB0812SH.pdf#page=5
[14]: https://doi.org/10.1093/jme/tjaf139
[15]: https://www.premier.com.bd/product/deepcool-xfan-80-case-cooling-fan/
[16]: https://shop.roboorion.com/products/1183-12v-3-inch-cooling-fan-80x80x25mm-robo-orion-bangladesh.html
[17]: https://store.roboticsbd.com/cooling-radiators-heatsink/4548-80x80x25mm-dc12v-03a-cooling-fan-robotics-bangladesh.html
[18]: https://www.startech.com.bd/deepcool-xfan-120-case-cooling-fan
[19]: https://www.startech.com.bd/deepcool-fd12-case-fan
[20]: https://www.deepcool.com/products/Cooling/fans/FD12-120mm-Fan/2024/19209.shtml
[21]: https://www.digikey.com/en/products/detail/delta-electronics/AFB0812SH/2560661
[22]: https://www.delta-fan.com/products/AFB0812SH.html
[23]: https://www.pololu.com/product/2577
[24]: https://manuals.plus/ae/1005005494775087
[25]: https://www.molicel.com/wp-content/uploads/INR18650M35A_1.4_Product-Data-Sheet-of-INR-18650-M35A-80096.pdf
[26]: https://makersbd.com/product/3s-8a-12.6v-18650-lithium-battery-protection-board-11.1v-12.6v-overcharge-over-discharge-protect-8a-3-cell-pack-li-ion-bms-90
[27]: https://hackspark.fr/en/power-and-energy/3076-3s12v8a-18650-lithium-battery-protection-board-hx-3s-03.html
[28]: https://shop.roboorion.com/products/1315-3s-1.2a-lithium-battery-inductive-active-equalizer-balancer-module-robo-orion-bangladesh.html
[29]: https://www.batteryspace.com/protection-circuit-module-pcm-with-equilibrium-function-for-3s-li-ion-battery-pack-at-8a-limit.aspx
[30]: https://www.ti.com/lit/an/snva557/snva557.pdf#page=12
[31]: https://robotechshop.com/shop/breakout-boards/ip2326-type-c-2s-3s-lithium-battery-charger-module-8-4v-12-6v-up-to-1-5a/
[32]: https://www.circuitpointbd.com/product/IP2326%20Type-C%202S-3S%20Lithium%20Battery%20Fast%20Charging%20Module
[33]: https://robotechshop.com/shop/%E2%80%A2prototyping/boards/2a-3s-type-c-bms-18650-lithium-battery-charger-board-step-up-boost-module/
[34]: https://store.roboticsbd.com/power-module-adapter/2356-type-c-15w-3a-18650-lithium-battery-charger-module-dc-dc-step-up-booster-fast-charge-ups-power-supply-12v-robotics-bangladesh.html
[35]: https://www.daraz.com.bd/products/ip2368-bidirectional-100w-fast-charging-module-type-c-interface-i455105575.html
[36]: https://datasheet.lcsc.com/datasheet/pdf/752f0c4a0b5b0a79a7f68752c4eac200.pdf?productCode=C5372184#page=17
[37]: https://manuals.plus/ae/1005009218974593

[38]: https://computermania.co.za/products/deepcool-xfan-80mm-case-fan-black
[39]: https://makerbazar.in/products/12-6v-bms-3s-25a-18650-lithium-battery-protection-board
[40]: https://www.daraz.com.bd/products/sanford-18650-7000mah-37v-flat-top-rechargeable-battery-i322902554.html
[41]: https://www.artronshop.co.th/product/732/
