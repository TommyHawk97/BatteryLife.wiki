

<table role="table">
  <thead>
    <tr>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Battery-Types">Battery Types</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Electric-Bikes">E-Bikes</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Laptops">Laptops</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Electric-Scooters">Electric Scooters</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Battery-Balancer">Battery Balancer</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Voltage-Difference">Voltage Difference</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Battery-Unit-Measurements">Battery Unit Measurements</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Series-Vs.-Parallel">Series Vs. Parallel</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Protection-Circuit-Module">Protection Circuit Module</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Power-Supply-for-Increasing-Voltage">Power Supply for Increasing Voltage</a></th>
      <th><a href="https://github.com/TommyHawk97/BatteryLife/wiki/Safety">Safety</a></th>
    </tr>
  </thead>
 </table>


# Lithium-ion

## Overview

In this family of batteries, lithium ions move from the negative electrode to the positive electrode when its discharging, so they would have to go through the four components in a lithium-ion cell: anode, cathode, separator and the nonaqueous electrolyte. Then make the journey back when it's charging. These batteries use an intercalated lithium compound as their material not metallic lithium. These batteries have a low self-discharge rate, high open circuit voltage, long life, high-power density, no memory effect and a slow loss of charge when not being used. But, one thing to note is lithium has high reactivity, which means there are limitations to the safety of building batteries.

### Lithium Cobalt Oxide (LiCoO2) – LCO

Has high specific energy that makes it a popular choice for mobile phones, laptops and digital cameras. The battery is made up of cobalt oxide cathode which has a layered structure and a graphite carbon anode. During discharge the lithium ions go from the anode to the cathode and during charge it is the opposite direction. Downside is the short life span, limited load capabilities and low thermal stability.

**Figure 1: Li-cobalt structure**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Figure%201.jpg)

Like other cobalt-blended Li-ion, Li-cobalt has a graphite anode that limits the cycle life by a changing solid electrolyte interface (SEI), thickening on the anode and the lithium plating while fast charging and charging at low temperature. Newer systems include nickel, manganese and/or aluminium to improve loading capabilities, cost and longevity.

This shouldn’t be charged and discharged at a current higher than its C-rating. For example, a 18650 cell with 2,400mAh can only be charged or discharged at 2,400mA. Forcing a fast charge or giving a load higher than 2,400mA can cause overheating and undue stress. It is recommended by the manufacturer that if you want an optimal fast charge, you will need a C-rate of 0.8C or about 2,000mA. The mandatory battery protection circuit limits the charge and discharge rate to 1C for the energy cell.
Figure 2 shows the performance of Li-cobalt in terms of specific energy or capacity that relates to runtime; specific power or the ability to give high current; safety; performance at high and low temperatures; life span reflecting cycle life and longevity; and cost.

**Figure 2: Snapshot of an average Li-cobalt battery**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Figure%202.jpg)

**Summary Table**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Lithium%20Cobalt%20Oxide%20Summary%20Table.png)

**C-Rate**

### Lithium Manganese Oxide (LiMn2O4) – LMO

This Li-ion forms a three-dimensional spinel structure that improves ion flow on the electrode, which results in lower internal resistance and improved current handling. Another advantage of spinel is high thermal stability and enhanced safety, but the cycle and calendar life are limited.
 
Low internal cell resistance enables fast charging and high-current discharging. In an 18650 package, Li-manganese can be discharged at currents of 20-30A with moderate heat buildup. You can also give one-second load pulses of up to 50A. A continuous high load at this current would cause heat buildup and the cell cannot exceed 80°C (176°F). This type is used for power tools, medical instruments, hybrid and electric vehicles.

Figure 4 shows the formation of a three-dimensional crystalline framework on the cathode of a Li-manganese battery. This spinel structure, which is usually composed of diamond shapes connected into a lattice, appears after initial formation.

**Figure 4: Li-manganese structure**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Figure%204.png)

Li-manganese has a capacity that is roughly one-third lower than Li-cobalt. Design flexibility allows engineers to maximize the battery for either optimal longevity (life span), maximum load current (specific power) or high capacity (specific energy). For example, the long-life version in the 18650 cell has a moderate capacity of only 1,100mAh; the high-capacity version is 1,500mAh.

Figure 5 shows the web of a typical Li-manganese battery. This type is not common anymore, they are only used for special applications.

**Figure 5: Snapshot of a pure Li-manganese battery**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Figure%205.png)

Most of these batteries blend with lithium nickel manganese cobalt oxide (NMC) to improve the specific energy and prolong the life span. The LMO is chosen for most electric vehicles, it is about 30 percent of the battery, and it gives the high current boost on acceleration; the NMC part gives the long driving range.

Li-ion research goes towards combining Li-manganese with cobalt, nickel manganese and/or aluminium as active cathode material. In some architecture, a small amount of silicon is added to the anode. This gives a 25 percent capacity boost; however, the gain is commonly connected with a shorter cycle life as silicon grows and shrinks with charge and discharge, causing mechanical stress. 

These three metals, as well as the silicon enhancement can enhance the specific energy (capacity), specific power (load capability) or longevity.

**Summary Table**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Lithium%20Manganese%20Oxide%20Summary%20Table.png)

### Lithium Nickel Manganese Cobalt Oxide (LiNiMnCoO2) — NMC

Here we have a cathode combination of nickel-manganese-cobalt(NMC). These systems can be served as energy cells or power cells. Like a NMC in an 18650 cell for moderate load condition has a capacity of about 2,800mAh and can deliver 4A to 5A; NMC in the same cell optimized for specific power has a capacity of only about 2,000mAh but delivers a continuous discharge current of 20A. A silicon-based anode will go to 4,000mAh and higher but at reduced loading capability and shorter cycle life. Silicon added to graphite has the drawback that the anode grows and shrinks with charge and discharge, making the cell unstable.

The secret of NMC lies in combining nickel and manganese. Nickel has high specific energy but poor stability; manganese has a benefit of forming a spinel structure to achieve low internal resistance but gives a low specific energy. Combining the metals enhances each other strengths.

NMC is for used for power tools, e-bikes and other electric powertrains. The cathode combination is usually one-third nickel, one-third manganese and one-third cobalt (1-1-1). Another combination is NCM with 5 parts nickel, 3 part cobalt and 2 parts manganese (5-3-2). You could also have combinations using various amounts of cathode materials. Nickel based systems have higher energy density, lower cost, and longer cycle life than the cobalt-based cells but they have a slightly lower voltage.
 
New electrolytes and additives enable charging to 4.4V/cell and higher to boost capacity. Figure 7 shows the characteristics of the NMC.

**Figure 7**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Figure%207.png)

**Summary Table**

![](https://github.com/TommyHawk97/BatteryLife/blob/main/Lithium%20Family%20Figures/Lithium%20Nickel%20Manganese%20Cobalt%20Oxide%20Summary%20Table.png)

### Lithium Iron Phosphate (LiFePO4) — LFP

Phosphate was discovered as cathode material for rechargeable lithium batteries in 1996. This kind gives good electrochemical performance with low resistance. Made possible with nano-scale phosphate cathode material. The benefits are high current rating and long cycle life, besides good thermal stability, enhanced safety and tolerance if abused.



## Assembly

[Build a DIY ebike battery from 18650 cells](https://www.youtube.com/watch?v=TY7FwffZ5vc)

## Charging

### Balance Charging the pack

When charging the cells, each cell should be at the same voltage. This will extend the range of the pack and the life expectancy as well.

### High Voltage Limit

Make sure that the charger's maximum voltage is the same as the max voltage of the cells.

### Low Voltage Limit

Also has a low voltage limit that you need to avoid in order to maximize the life and the cells and the range as well.

## Testing

The way to test these batteries is by using a multimeter. Firstly, you would set the meter to DC (direct current), then you would place the two meter leads on both electrodes of the battery cell, top and bottom. This will show you the voltage of the cell.

### Temperature

Don't let lithium batteries get hot, warm is fine just don't let them get too hot. You can easily test this with your finger. 

### How to tell if the battery is bad

You can tell when the battery won't take charge anymore, if you can see it swell a bit and if the battery heats up quickly.

### Why the battery is not charging

Lithium chargers won't charge a battery if its voltage is below a low limit, Li-ion cells don't recover if their voltage is below a certain level, so those cells are dead. The pack can't be served and trying to recharge them with most of the chargers is impossible. 

### Can you revive a lithium-ion battery?

Most of the lithium-ion battery chargers can't revive cells that have been deeply discharged.

### Can they explode?

A charged battery has a more unstable chemical state which can make it explode easier, an uncharged battery can still burn or explode since Lithium is a highly reactive element, it will oxidize immediately when it comes into contact with air and it will react explosively when in contact with water.

## Storage of Lithium Battery Packs

Don't store these batteries fully charged or discharged but, about halfway. Suggest you charge to 80% and leave them as that. If you're gonna store them for a long time, keep them charged at about 50% and put them in a fire-safe place. If you are choosing between storing your batteries full or empty, always choose full because this will stop them from going to a level where they can't be safely charged. The BMS will shut down and you could ruin these batteries if they go below the low voltage cut off. The BMS (battery management system) stops your batteries from overcharging or discharging and keeps a check on the safety and the health of your pack.

# Lithium Polymer – LiPo

## Overview

This battery uses a positive and a negative electrode along with a gel-like electrolyte or a solid porous chemical. These batteries have a less chance of leaking electrolytes which can cause thermal run away compared to Li-Ion. So they are a bit safer but, not completely immune to problems like being stressed, overheated or punctured. One disadvantage is the life cycle is shorter and the batteries store less energy than Li-ion and they also use protection circuits to keep voltages in safe limits.

# Lead (Gel) Batteries

## Overview

A lead acid battery that is valve regulated. Can also be used in places that doesn't have ventilation since they produce very little fumes.

How this battery works is with having a quantity of an electrolyte and sulphuric acid combined with silica fumes. The result of this chemical reaction is an immobile gel like mass which is why we give these batteries their name. These batteries are maintenance free since they use one-way open valves that let the internal gasses recombine into water, so we don't have to top up on distilled water or check the water level. 

# LiFePo4

## Overview

A category of the lithium family with a composition that uses no cobalt oxide and have the benefits of increased power output, faster charging, longer lifetime and reduced weight. this battery won't explode in the typical wrong conditions, making them safer than others. These batteries stop the worry of cobolt entering the environment through wrong disposal.

# Ni-Cd

## Overview
On these batteries, nickel oxides are for the positive electrode, cadmium oxide and cadmium metal is for the negative side. Substrates and collectors of electrodes will use metallic nickel in either sintered form or foam electrode , and there is a third element used as electrolyte which is usually potassium Hydroxide (KOH). There is a legal ban of cadmium since it is toxic, this led to Ni-Cd batteries not being used in a lot of applications except for applications that need special performances that can't be done with other battery systems such as high power performance at low temperature or long service life in high temperature. Also cadmium is behind the "memory effect" which makes the battery lose its charge faster as it gets older, this is caused by the formation of Cadmium crystals inside the battery which are difficult to dissolve.

# Sealed Lead Acid Battery – SLA

A type of lead-acid battery where the battery case does not give access to the cell compartments, this kind of battery is used for modern motorcycles, ATVs, home alarm systems, toys, backup systems, workout equipment, generators, etc. The manufacturers of these kind ensure that there is enough electrolyte solution inside of the cells to make the service the batteries last. Always check what the seller or the manufacturer means by "Sealed Lead Acid" since the electrolyte can stored in the following ways:

* A liquid means it is flooded lead acid and can't be mounted at angles or used in applications with excessive vibrations.

* Inside a glass mat means its an absorbent glass mat and cannot be used in applications with excessive vibtrations.

* A silicon gel means it is just gel which can be used anywhere.

# References

## [How To Test Ebike Li-Ion Battery With Multimeter](https://bikehike.org/how-to-test-ebike-li-ion-battery-with-multimeter/#Can_you_test_lithium_batteries_with_multimeter)

## [The Truth About NiCd Batteries](https://hardwaresecrets.com/the-truth-about-nicd-batteries/)