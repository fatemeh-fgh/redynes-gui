<style>
@page { size: A4 portrait; margin: 15mm; }
body { max-width: 180mm; margin: auto; font: 11pt/1.45 Arial, sans-serif; color: #202c33; }
h1, h2, h3 { line-height: 1.17; color: #163f53; }
h1 { font-size: 24pt; margin-bottom: 4pt; }
h2 { font-size: 18pt; margin: 14pt 0 8pt; }
h3 { font-size: 12pt; margin: 12pt 0 4pt; }
p, ol, ul { margin: 6pt 0; }
li { margin: 3pt 0; }
img { max-width: 100%; max-height: 93mm; display: block; margin: 8pt auto 0; }
img[alt^="Calculated rotor"], img[alt^="Loaded FCR"] { max-height: 80mm; }
img[alt^="Mechanical loss"] { max-height: 77mm; }
img[alt^="Overall losses"] { max-height: 92mm; }
p:has(> img) { margin-bottom: 2pt; }
p:has(> img) + p { font-size: 9pt; color: #475b65; margin-top: 0; }
table { width: 100%; border-collapse: collapse; }
th, td { padding: 4pt 6pt; border-bottom: 1px solid #becbd0; text-align: left; vertical-align: top; }
th { background: #eaf0f2; }
.page { page-break-after: always; }
</style>

# ReDynEs Design Modification

**User manual · December 2026**

TU Dresden’s ReDynEs research group studies how flywheels can store energy in a spinning rotor and release it to support the power grid as wind and solar generation fluctuate. Developed for this project, the Design Modification app helps you size a flywheel energy storage system (FESS) and explore how design choices affect its cost and energy losses. [About the ReDynEs project](https://tu-dresden.de/ing/maschinenwesen/imd/bm/forschung/forschungsprojekte-1/redynes-nachwuchsforschergruppe)

## 1. Calculate a flywheel design

For a first run in the **FESS Design Tool**, leave the starting values in place and select **Compute**.

![FESS Design Tool with the default inputs, empty results tables and Compute button](images/home.png)

*Figure 1. Enter requirements on the left. The middle and right panels fill in after a successful calculation.*

1. Under **System requirement**, enter the rated power in kW, energy capacity in kWh and discharge time in seconds. Set the maximum speed in rpm, safety factor and rotor material.
2. Leave **Disc selection mode** on **Automatic** to try one- and two-disc designs. To specify a disc count and shape yourself, choose **Manual**, then select a constant-height or constant-stress disc.
3. Keep the default air gaps for a first run. If you have known clearances, enter them in metres under **Windage loss parameters**. Windage is the drag from gas around the spinning rotor.
4. Select **Compute** and wait for the progress indicator to finish. The rotor and bearing tables and the rotor drawing show that a design is ready.

**If an entry is rejected**, the app restores its previous value. Read the relationship in the message. For example, if the requested power and duration need more energy than is available, increase the capacity first or shorten the discharge time.

<div class="page"></div>

### 1.1 Set the system requirements

Start with the duty the flywheel must deliver. Power describes how quickly it delivers energy. Capacity describes how much energy it stores at full speed.

| Input | What to enter |
| --- | --- |
| **Rated power [kW]** | The power the flywheel must supply during discharge. Use the rating for the design you are calculating. |
| **Energy capacity [kWh]** | Total stored energy at maximum speed. Some energy remains in the rotor when it reaches its minimum operating speed. |
| **Discharge time [s]** | How long the flywheel must deliver rated power. Enter seconds. For a two-minute discharge, enter **120**. |
| **Max. speed [rpm]** | The upper operating speed. The app sets the lower speed to half of this value. A maximum of 3,000 rpm gives an operating range of 1,500–3,000 rpm. |
| **Rotor material** | Choose the steel grade for the rotor. The app uses that material’s strength when checking the design. |
| **Safety factor** | The required margin against yielding, when the material starts to deform permanently. A larger value lowers the stress the design may carry. |

**Check power, capacity and duration together.** With the starting values, 250 kW for 30 seconds requires about 2.08 kWh (250 × 30 ÷ 3,600). The app allows 73.5% of the entered capacity for discharge, or 14.7 kWh for the 20 kWh example. This accounts for energy retained at minimum speed and the app’s efficiency allowance. The starting values pass this check.

### Choose the discs and set their clearances

With **Automatic**, the app evaluates four combinations: one or two constant-height discs (CHD), and one or two constant-stress discs (CSD). With **Manual**, choose the **Number of discs** (1–4) and **Disc type**. A constant-height disc has uniform thickness. A constant-stress disc has a shaped profile.

| Windage loss input | Where the clearance is measured |
| --- | --- |
| **Radial air gap [m]** | From the disc’s outer rim to the surrounding enclosure. |
| **Upper axial gap [m]** and **Lower axial gap [m]** | From the top and bottom faces of the disc assembly to the enclosure. The two gaps can differ. |
| **Inter-disc gap [m]** | Between adjacent disc faces on a multi-disc rotor. A single disc has no inter-disc gap. |

Enter these distances in **metres**. For example, a 10 mm radial clearance is **0.01 m**.


<div class="page"></div>

### 1.2 Adjust design assumptions

Keep **Default** for a first calculation. Switch to **Custom** when you know a physical limit, such as the largest rotor diameter your enclosure can accommodate. Only the editable fields need your input.

| Field in **Design assumptions** | What it controls |
| --- | --- |
| **Min. diameter [m]** and **Max. diameter [m]** | The smallest and largest rotor diameters the app may consider. A tighter interval leaves fewer design options. |
| **Min. diameter-to-height** and **Max. diameter-to-height** | The allowed disc proportions. A higher ratio gives a flatter disc for the same diameter. Keep each minimum below its maximum. |
| **Balancing grade [mm/s]** | The assumed quality of rotor balancing. A smaller grade means less residual imbalance, which affects the predicted vibration. |
| **Deflection ratio [%]** | The maximum allowed sideways movement of the shaft, expressed as a percentage of disc diameter. For a 2 m disc, 0.05% corresponds to 1 mm. |
| **Frequency margin [%]** | The requested separation between critical speeds and the operating speed range. A critical speed is one at which imbalance can excite a natural vibration of the rotor. |
| **Vacuum pressure [Pa]** | Gas pressure inside the enclosure. This enters the windage estimate because the rotor spins through the remaining gas. |
| **Specific R**, **Temperature** and **Viscosity** | The gas constant, temperature and resistance to flow assumed for the enclosed air. The app displays these values for reference. |

**Try a diameter limit.** First select **Compute** with the defaults and note the rotor diameter in the results. Switch to **Custom**, enter your available **Max. diameter [m]**, then select **Apply**. Read the new diameter and disc count, or the reason the app could not find a design.

- Before your first run, use **Compute** to calculate with the active assumptions. After a successful run, use **Apply** when you change an assumption and **Compute** when you change a system requirement.
- To undo one assumption, use the reset icon beside that field and select **Apply**. To return to all default assumptions, switch to **Default** and apply the change.
- **No Solution Found** means the app could not select a design under the current requirements and limits. Read the message, then revisit the last change. The main **Reset** button starts over, clears results and closes related windows.


<div class="page"></div>

## 2. Read the results for your calculated design

After **Compute** finishes, read the rotor and bearing tables in the middle of the main screen. Scroll down for additional rows and across if a specification is cut off. Select **Inspect** above the drawing for a larger view of the rotor profile.

![Calculated rotor and bearing tables beside the rotor drawing and enabled analysis buttons](images/results.png)

*Figure 2. The starting values give one disc, a rotor height of 0.78 m and a diameter of 2.16 m. The drawing shows radius on the horizontal axis and height on the vertical axis.*

| Rotor result | How to read it |
| --- | --- |
| **Disc type**, **Number of discs**, dimensions and **Mass** | Check which configuration the app selected and whether the rotor fits the space available. |
| **Inertia**, **Specific energy**, **Specific power** | Inertia measures resistance to a change in rotational speed. The specific values give energy and power per kilogram and help compare rotors of different masses. |
| **Maximum stress**, **Maximum stress source**, **Safety factor** | Read these together to see the highest calculated stress, where it occurs and the resulting strength margin. Figure 2 shows the disc hub as the source. |
| **Criticality** and **Frequency separation margin** | A subcritical design operates below its first critical speed. A supercritical design passes a critical speed on its way up to the operating range. Check the reported margin because the app can select a design with a reduced margin. |
| **Required bearing damping**, **Housing stiffness**, **Maximum shaft deflection** | These describe the support and predicted shaft movement. A dash in the damping row means the design does not require a calculated damping value. |

**Bearing design results** lists the type, designation and bore diameter of each radial bearing. The axial bearing supports the rotor along its axis. Its entries include the pole area, nominal air gap and coil current.


<div class="page"></div>

### 2.1 Examine power losses for this design

From **Analysis results** on the main screen, select **Loss assessment**. The window uses the rotor and bearings from your last successful calculation. If you have edited a requirement, select **Compute** first so that the losses correspond to the revised design.

![Mechanical loss plotted against rotational speed for the calculated flywheel](images/design-losses.png)

*Figure 3. At 3,000 rpm the total mechanical loss is about 5.5 kW. Gas drag (windage) accounts for about 3.4 kW and the bearings together account for about 2.1 kW.*

1. On **Mechanical Loss**, find the operating speed along the bottom axis. Move up to the **Total mechanical loss** curve and read the power in kW on the left. The total already includes windage and all three bearing contributions.
2. Compare the component curves at that same speed. In Figure 3, bearing losses exceed windage at 1,500 rpm, but windage is the larger contributor at 3,000 rpm.
3. Switch to **Auxiliary Loss** to see the power used by supporting equipment, including pumps, fans and sensors. These loads appear separately from the mechanical total. Close the window to return to the design.

### 2.2 Explore vibration and capital cost

| Select under **Analysis results** | What the view shows |
| --- | --- |
| **Campbell diagram** | Natural vibration frequencies as the rotor speeds up. Intersections with the rotational-frequency line indicate potential critical speeds. Use **Y-axis max limit** to focus on the frequency range of interest. |
| **Disc freq. response** | How strongly the disc responds to imbalance across the speed range. Peaks identify speeds where vibration is amplified. |
| **Eigenforms figures** | The shapes the rotor takes in different vibration modes. Look for where the shaft bends most in each shape. Use the table’s **Maximum shaft deflection** for the calculated displacement in mm. |
| **Capital cost** | Estimated investment for the chosen design. Read the total above the chart and compare the bars to identify the most expensive components. The vertical scale is thousands of euros. |


<div class="page"></div>

## 3. Trace a possible component failure

Select **Fault tree analysis** on the main screen. You can explore the trees before calculating a design. The overview arrows show which other components a failure can affect.

![Mechanical component fault tree overview with type selectors and four component buttons](images/fault-tree.png)

*Figure 4. Choose the component type at lower left, then open its tree using the matching button in the diagram.*

1. For a rotor or bearing, choose **Rotor type** or **Bearing type** first. Then select **Rotor fault tree** or **Bearing fault tree**. The coupling and housing buttons open their trees directly.
2. In the tree window, start at the failure you want to understand and follow its branches back to possible causes. **≥1** means any one of the connected causes is sufficient. **&** means the causes must occur together.
3. Use **Zoom in** to read a branch and **Fit to window** to recover the overview. Close the tree to choose another component. Select **Back** on the overview to return to the design.

![Steel rotor fault tree with zoom controls and logic gates](images/steel-tree.png)

*Figure 5. In the steel rotor example, “Leak in housing” and “Failure of vacuum system” feed an OR gate leading to “Loss of vacuum.” The tree shows possible causes without assigning probabilities.*

<div class="page"></div>

## 4. Explore a reference design

The two reference designs are worked examples of how flywheels support a power grid. Each opens in its own window with fixed specifications and results. You can explore them before or after calculating your own design.

1. On the main screen, select **FCR reference design** for Frequency Containment Reserve or **FFR reference design** for Fast Frequency Response.
2. In the example window, select **Load reference design**. When loading finishes, review **Key technical specifications**, including the number of flywheel units in the example.
3. Under **Design results**, select **Rotor geometry** for the drawing, **Design parameters** for the table or **3D Model** for an assembly view.

![Loaded FCR reference design with rotor geometry, technical specifications and performance indicators](images/reference.png)

*Figure 6. The loaded FCR example has eight flywheel units. The lower-left panel shows the operating results for this reference case.*

| To explore | Select |
| --- | --- |
| Component costs or losses | **Capital cost breakdown** or **Loss characteristic** under the rotor drawing. Section 5 explains the loss viewer. |
| How the system operated | **Reference Use Case** for the scenario and findings, or **Operational Simulation Framework** for how the simulation works. |
| Detailed results | **Mechanical analysis results**, **Electric drive control results** or **Energy management results**. Use **Inspect** to enlarge an individual plot. |

**Read the operating indicators.** In **Performance evaluation**, availability gives the percentage of time the example was available, and mean speed summarizes its operation. Equivalent full cycles express accumulated cycling per unit. **Total income (annual result)** is the financial result for the simulated year. A negative value indicates a loss for that case.

Use **Back** for the reference overview. Return to the **ReDynEs Design Modification** window to edit your own design.

<div class="page"></div>

## 5. Explore losses for a reference design

Open this viewer from the loaded **FCR** or **FFR** example. Its component data and plots belong to that reference case. For a design you calculated on the main screen, use section 2.1.

1. In a loaded reference design, select **Loss characteristic**. Choose a component such as **E-machine losses** to inspect its plots, then use **Back** to return to the loss menu.
2. Select **Overall losses**. Enter **Specific speed [rpm]** and **Specific power [kW]** for the operating point you want to check.
3. Select **Compute** and read **Total losses [kW]**. The plots show the reference loss map and the component shares at maximum speed. Changing the operating point updates the numeric total.

![Overall losses view of the reference design with operating-point inputs and loss breakdown](images/overall-losses.png)

*Figure 7. At 3,000 rpm and 200 kW, the FCR example reports 61.82 kW of total losses.*

**Read the three results separately.** The number beside **Total losses [kW]** answers “How much power is lost at the speed and power I entered?” The coloured surface shows how reference losses vary across speeds and powers. The bar chart breaks down the maximum-speed example by component. In Figure 7, bearings contribute the largest share, about 43%.

To check another operating point, change the speed or power and select **Compute** again. Compare the numeric totals. Use **Back** to explore the converter, electric machine, windage, bearings or auxiliary systems individually.

<div class="page"></div>

## Further reading

For more detail on the technical work behind the app, see the *ReDynEs project final report*, available at X.
