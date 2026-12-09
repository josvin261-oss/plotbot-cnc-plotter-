plotbot

plotbot is a desktop pen plotter i built for hack club fallen, its basically a little machine that draws for you. two nema 17 stepper motors pull a pen carriage around on the x and y axis using gt2 belts, and theres a small servo that handles lifting the pen up and setting it back down between strokes. the brain of it is an arduino uno sitting on a cnc shield. it reads a small set of g-code commands over usb, so you can turn an svg into paths in inkscape and send those over.

the reason i built this in the first place is honestly just cause ive never been great at keeping up with writing notes and assignments by hand, so i figured i'd offload that to a machine instead.

the assembly

![plotbot assembly layout](images/assembly.png)

![hack club lid](images/lid.png)

right now the drawing area is targeting somewhere around 200mm by 250mm, though thats still a placeholder until i confirm the travel. one axis runs on a linear rail and the other moves a pair of rods through the carriage. the motors run through two tmc2208 drivers, and an sg90 handles the pen lift. the bom uses a 12v 5a supply, with a buck converter set to 5v for the servo and fan.

## CAD source

the [FreeCAD assembly source (PlotBot-Assembly.FCStd)](cad/PlotBot-Assembly.FCStd) includes the printed parts, frame, motors and electronics. the motor mounts, bearings and pen slider are lined up with the holes in the parts, and the electronics box sits flat with its lid on. the bought parts are nominal models, so their exact shape can vary with the seller. the rail, arm and pen lift have separate movement groups in freecad. these are manual position controls, not a motion simulation, and the belts only show the saved position.

## STEP files

- [BaseEnd-Idle.step](cad/step/BaseEnd-Idle.step)
- [BaseEnd-Powered.step](cad/step/BaseEnd-Powered.step)
- [ElectronicsHousing-Lid.step](cad/step/ElectronicsHousing-Lid.step)
- [ElectronicsHousing.step](cad/step/ElectronicsHousing.step)
- [FingerDial.step](cad/step/FingerDial.step)
- [PenSlider.step](cad/step/PenSlider.step)
- [RaftMount.step](cad/step/RaftMount.step)
- [ServoArm.step](cad/step/ServoArm.step)
- [Y-Pen-End.step](cad/step/Y-Pen-End.step)
- [Y-Servo-Housing.step](cad/step/Y-Servo-Housing.step)

the [step files](cad/step) are cleaned solids from the original meshes, so they dont have sketch history. the [stls](cad/stl) use millimetres. import them at 100% scale, one of each and two fingerdials. the lid lettering comes from the [hack club flag](https://hackclub.com/brand/). a and b use solid silhouette holes so there arent any loose centres or connecting strips.

the servo housing now has a 5.2mm clearance opening for the nominal 4.8mm output shaft. if youve already printed it, check that opening and file it slightly wider if needed. the other printed part dimensions are unchanged.

i still need to check the actual servo fit, m5 pen-idler axle fit, belt tension, switch actuation and full travel before calling the mechanical build tested. belt teeth and the folded ends inside the clamps arent shown in the cad. the three m3x10 carriage bolts each need 3mm of washers so they dont bottom out in the rail block. check the actual screw engagement before tightening them.

using it

once its built, mount the frame somewhere flat, tape your paper down and put a pen in the holder. adjust the height so the tip just touches the paper when the servo is down. power the cnc shield with 12v and plug the uno into your computer over usb.

open or make an svg in inkscape and convert the paths to straight-line g-code moves in millimetres. the sketch here is a custom prototype, so dont assume a grbl sender will work with it. send one line at a time at 115200 baud and wait for `ok`. theres a short [firmware guide](firmware/README.md) and a [20mm square](firmware/square-20mm.gcode) to start with.

the firmware compiles for an uno and has passed simulated command and switch checks, but i havent tested it on the machine yet. send `M17` to enable the motors, then `$H` to home. homing now checks both switches, and `!` stops motion. start with small moves and the pen lifted, and keep a way to cut motor power nearby.

wiring

![wiring diagram](images/wiring.png)

usb powers the uno. set the buck converter to 5.00v before connecting the servo or fan. all grounds connect together, but dont connect the buck's 5v output to the uno's 5v pin. check driver pin labels and motor coil pairs before powering it up.

schematic

![power and motors](images/schematic.png)

![switches, servo and fan](images/schematic-aux.png)

theres no custom pcb, just the uno, shield and modules shown here. d11 may be labelled z+ on the shield, so check continuity. set the drivers for 16 microsteps and set their current limit using the instructions for your exact tmc2208 carrier.

parts and cost

the [bom](bom.csv) has the quantities, links and prices in usd, with a $64.62 total before shipping, rod cutting and reprints. the uno, shield and printed parts are already owned, so those are marked as zero new cost. local items are estimates, and their links are references rather than quotes.

prices and stock were checked on 5 december 2026. the conversion uses the ecb rates from 4 december, about 92.979354 inr per usd. the exact rate and source links are in the csv. check the adapter has a 5.5 x 2.1mm centre-positive plug before buying it.

