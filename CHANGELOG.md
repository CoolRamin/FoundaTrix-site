# What's new in FoundaTrix Studio

Every release of FoundaTrix Studio in the Microsoft Store, newest first. The same notes are on the website at
https://www.foundatrix.com/whats-new/, which is the authoritative copy; this file mirrors it for readers of this repository.

## Version 1.215 (December 27, 2026)

Pile caps on the corrected soil response of PileTrix Studio, and footings that StruTrix Studio's seismic evaluation can stand a building on.

### Results that change

- **A cap on piles in sand, in clay or in layered soil changes: run it again.** Footings on soil are unchanged.
- In sand, a pile's lateral resistance between about one and five diameters down had read up to a quarter too high; under cyclic loading, the coefficients now follow the published chart.
- In a layered soil, the stress at a depth is the weight of the soil actually above it, and a sand's stiffness is taken at its actual depth.
- A drilled pile's side friction in clay follows the 2018 edition of the FHWA's drilled shaft manual: higher in soft clay, up to a quarter lower in stiff.

### New

- **Footings under a building's seismic evaluation** — StruTrix Studio's evaluation by ASCE 41-23 can read a design's footings from the same cloud job: a footing states the soil's stiffness and its expected bearing capacity, and a pile cap its expected capacities.
- A clay's strength test and a silty sand, stated in PileTrix Studio, come with the pile model.

In the Microsoft Store as version 1.2.15.0.

## Version 1.212 (December 21, 2026)

Pile caps designed to ACI 318-19, deep ones by strut and tie, drawn inside the cap.

### New

- **Pile caps designed to ACI 318-19** (Pro) — bottom and top bars, one-way shear, two-way shear about each pedestal and each pile or group of close piles, and the bars' development. The rules for piles, pedestals and ties under earthquake are applied, and a cap of an L or a T is designed too. [See a pile cap](https://www.foundatrix.com/#piles)
- **Deep caps by strut and tie** (Pro) — by ACI 318-19 Chapter 23, the struts and ties drawn inside the cap, coloured by ratio, and printed in the report.
- A cap states how far its piles enter it and how their bars end in it: straight, hooked or headed.
- **A model holding Pro content saves to a file on your computer** with an active Pro subscription, with everything in it.

### Results that change

- Two-way shear of a footing is checked on the shortest critical section near a side, at a corner or across a narrow footing. Run a footing with a pedestal near its side again.

### Improved

- Edit Project… is the same whole form for a model in the cloud or a file on your computer, and a model's file keeps the client and the site.
- A large model saves to the cloud with its progress shown, and the save can be cancelled.

In the Microsoft Store as version 1.2.12.0. Pile caps need PileTrix Studio's subscription or trial as well.

## Version 1.193 (December 13, 2026)

The whole program debugged and improved, worked examples in the cloud, model files from your AI assistant, notices that fade, and a view that frames your model closely.

### In this release

- **The whole program debugged and improved.** Results that change: an allowable-stress wind uplift combination of a vessel, exchanger or pipe support resists with six tenths of the dead load (PIP STC01015); a horizontal vessel's or exchanger's wind is never below 16 psf, and its wind across the unit is shared half to each pier; the overturning and sliding lamps judge each combination against its own required ratio; the report's cover says NOT OK wherever its lamp is red. The User's Manual lists every correction.
- An octagonal footing loaded straight at a corner is no longer reported overturning, and the stability tables print "> 1000" where nothing overturns or slides.
- **Steel design** (Premium) — an ASTM A500 Grade C round tube at 50 ksi, an A1085 tube at its nominal wall (AISC 360-22 Section B4.2), a pipe's tabulated radius of gyration, Section H1.2's increase of Cb in tension, and a torque left only by the analysis's round-off taken as none.
- **Worked examples** (free account) — the cloud browser's new Examples list holds worked examples for every signed-in engineer. Open a foundation model of one as your own copy, not linked to the example, and save it into one of your own jobs.
- **File > Open Model File** — a model your AI assistant wrote to a file opens as a new model, not yet saved, checked and built as the cloud would build it, with a progress window and Cancel. It is the way to hand the program a model where the assistant's workspace cannot reach the cloud. A large footing can also travel between your computer and your assistant as a file. [About AI assistants](https://www.foundatrix.com/#assistant)
- **Notices that fade** tell you what just happened, at the foot of the Studio: a save, a finished run and how its footings came out, results going out of date, a request from an AI assistant.
- The view: Zoom Extents and the standard views frame what is drawn as closely as the window allows, Zoom Window draws its window as a rectangle on the screen, the wheel zooms toward the model at a steady rate, and name labels no longer stand over one another.
- The title bar names a cloud model's job and model, and opening a model from the cloud shows its steps in a progress window once it takes more than a second.
- A wizard page shows the first sentence of its explanation and opens the whole of it from a **?** beside its heading.
- The software the program is built on is updated, the package carrying the .NET runtime that corrects a published security weakness.

In the Microsoft Store as version 1.1.93.0.

## Version 1.168 (November 7, 2026)

Footing loads read from a StruTrix Studio structure, a view that turns about your model, and the User's Manual rearranged.

### New

- **File > Import > From StruTrix Studio** (Premium) — a StruTrix Studio structure saved in this model's cloud job gives the model its loads: its supports' reactions, read by load case or as its strength and allowable stress combinations, placing a footing at each support or loading the pedestals there. Its latest saved version is taken before every run. It needs your own StruTrix Studio subscription or trial as well. [How it works](https://www.foundatrix.com/#structure-link)

### Improved

- With nothing selected, the view turns about the centre of the model, and a pan holds the point you pressed on under the cursor.
- The User's Manual is rearranged in seventeen sections, with an engineering notice, getting started, a section on verification, and a tutorial with pictures of the program.

In the Microsoft Store as version 1.1.68.0.

## Version 1.161 (November 1, 2026)

The calculation report free for everyone, a new ribbon, and dimensions in feet and inches.

### New

- **The calculation report, free for everyone** — with no account needed. Your firm's name, logo and the line under it on the report remain a premium feature. A foundation on piles is still reported with both programs' subscriptions.
- **Member Detail** (Premium) — every steel check of a stand or rack member worked equation by equation, in a window and as a PDF, from the Steel pane.

### Improved

- **A new ribbon**: Model, Modify, Drafting, Loads, Analysis, Results, Design, Tables and View, with Move and Copy by an increment, Rotate Copy, the drafting grid and object snaps as buttons, and Select by Criteria. Theme and Units are on the Home tab; the Work Plane and Visibility groups are on the Model tab as well.
- Dimensions lie in the plane of the edge they measure and read in feet and inches to the fraction you choose in Settings; a distance typed on the command line takes feet and inches.
- The opacity and colour of hidden objects are in Settings > Model View; at 0% a hidden object is not drawn.
- Pile models are copied from PileTrix Studio, the new name of PileAxis.

In the Microsoft Store as version 1.1.61.0.

## Version 1.147 (October 20, 2026)

Your AI assistant runs what-if analyses on your computer, and only you apply what it proposes.

### New

- **What-if analyses on your computer** — turn it on in the account menu, and an AI assistant connected to your cloud can read a footing of the open model, run it and up to eight changed versions with this program's own analysis and design on copies of your model, and propose one to you. Only you can apply a proposal, from the new Assistant Requests pane, and one Ctrl+Z takes it back. [See how](https://www.foundatrix.com/#assistant)
- An assistant can also create a footing as you would draw it, with its pedestals, anchor rods, loads, a strap and its partner, or piles.

### Improved

- The Loads menu draws the loads of one load case at a time; Wizard Loads draws a wizard's load sets.

In the Microsoft Store as version 1.1.47.0.

## Version 1.144 (October 18, 2026)

A footing's loads from service loads or from your own combinations, the Combinations pane, and exact picking in every view.

### New

- **Loads from** — a footing takes its loads either from service loads, which the program combines by ASCE 7-22, or from your supplied combinations, which it analyses as they are, never both. The model check tells you when loads are kept but not read.
- **The Combinations pane** beside the Loads pane, and each combination can be included or excluded.
- **Your account menu** — click your avatar for who is signed in, Messages and Sign Out. A red dot means you have unread messages from RamisoftSolutions, such as release notes and service notices.
- An AI assistant connected to your cloud projects can now search every project and model you can open in both programs.

### Improved

- A supplied combination now states only its dead and live factors, the two the program applies to the footing's own weight, the soil over it and the surcharge.
- The Loads pane is now a sheet like the Tables: paste, formulas, sort and filter.
- Picking is exact in every view, small parts and turned views included, and a window selection takes only what is in front of the camera.

In the Microsoft Store as version 1.1.44.0.

## Version 1.130 (October 15, 2026)

Foundations on piles, with PileTrix Studio, and Run All.

### New

- **Pile-supported foundations** (Premium) — a footing can now stand on piles. Copy pile models from the PileTrix Studio (then PileAxis) analyses in the same cloud job, place piles one at a time, as rows and columns or a ring, or in a table, and analyse the rigid cap on its piles under every load combination. Each pile is checked for compression, uplift, lateral soil resistance and section strength, with the results drawn on the model and printed in the report. It needs an active subscription or trial to PileTrix Studio as well as to FoundaTrix Studio. The cap's concrete is not designed in this version. [See it](https://www.foundatrix.com/#piles)
- **Run All** analyses and designs every footing at once.
- **Equipment on no pedestals** (Premium) — a substation unit's or a pipe support's base plates can bear directly on the footing.

### Improved

- Choose one load combination on the Results tab to show the bearing pressure on every footing.
- Help on hover waits for the pointer to rest, and its timing is in Settings.
- Results are marked out of date whenever the model changes, whatever changed it.
- Each program now has its own trial, starting the first time you sign in to it.
- An updated Revit add-in (1.0.1).
- Includes the October 2026.NET security update.

In the Microsoft Store as version 1.1.30.0.

## Version 1.121 (October 11, 2026)

The first release in the Microsoft Store.

### In this release

- **Rigid foundations of any type and shape**: spread, combined, strapped and mat foundations on any outline, carrying any number of pedestals, under columns, vertical and horizontal vessels, heat exchangers, substation equipment and pipe supports.
- **The whole site in 3D**, drawn with drafting precision (coordinates, object snaps, set-out grid lines, and move, copy, rotate, array, mirror and measure, each a single undo step), or typed into spreadsheet-style tables that stay in step with the model.
- **Bearing pressure solved exactly** under a rigid base, a partly lifted base included, with overturning and sliding, on the ASCE 7-22 combinations, strength and allowable stress, seismic included.
- **Concrete design to ACI 318-19**: one-way shear and flexure from a swept envelope, four mats sized and the bars picked, two-way shear, pedestal interaction on a full biaxial strength surface, strap footings, and cast-in anchor rods to Chapter 17.
- **Wizards** for vertical vessels, horizontal vessels and heat exchangers, substation equipment and pipe supports, each decision recorded with the clause behind it (Premium)
- **Steel stands and racks to AISC 360-22**, analysed as 3D frames by the direct analysis method, members by LRFD, base plates to AISC Design Guide 1 (Premium)
- **The typeset calculation report**, every derivation printed symbolically and with your numbers substituted, then a premium feature and free for everyone since version 1.161
- **Export to IFC 4.3 and to Revit** as native elements through the included Ramisoft Revit add-in (Premium)
- **Cloud projects** with version history, a recycle bin and organization sharing, free with sign-in, and a connector for your AI assistant.
- Imperial and metric units, light and dark themes, undo and redo that reach back past a save, and the complete User's Manual inside the program.

In the Microsoft Store as version 1.1.21.0.
