![Front Assist stops the car in front of a wall](docs/braking.jpg)

# Vehicle Extended Functions

Driving aids for anything you build with a driver's seat in **Scrap Mechanic Survival**:
a reversing camera, parking sensors, emergency braking, hill assist, cruise
control that keeps its distance, and a touch screen navigation unit to run it all. Built on [SMLoader](https://github.com/CazymirTM/SMLoader).

> Requires **SMLoader 1.6.2+** · Scrap Mechanic **1.1** (Steam, Windows x64) · Survival

## The parts

| Part | What it does | Recipe |
|---|---|---|
| **Body Control Module (BCM)** | Powers and runs the others. Press E for its settings and batteries. | 10 Metal Block 1, 5 Circuit Board, 1 Component Kit |
| **Backup Camera** | One block. Opens by key or when you reverse; its guide lines bend with the steering. | 2 Metal Block 1, 2 Glass Block, 2 Circuit Board |
| **Parking Sensors** | Each one watches the side it faces and beeps faster the closer you get. | 2 Plastic Block, 1 Circuit Board |
| **Front Assist** | Radar. Warns of a crash and brakes, in reverse too. Needs Parking Sensors to brake. | 6 Metal Block 1, 2 Plastic Block, 4 Circuit Board, 1 Component Kit |
| **Hill Assist** | Holds the brakes for 5 seconds when you stop on a hill, so you can drive off without rolling back. Works by itself, can be switched off in the BCM. | 4 Metal Block 1, 2 Circuit Board |
| **Cruise Control** | Holds a speed in km/h or mph. | 4 Metal Block 1, 3 Circuit Board |
| **Adaptive Cruise Control (ACC)** | Cruise control that keeps its distance, stops and drives on. Needs wires to Front Assist and the Multi-Function Camera. | 6 Metal Block 1, 5 Circuit Board, 1 Component Kit |
| **Multi-Function Camera** | Recognises robots, animals, vehicles and blocks, and who is about to step into your path. Alone it does nothing. | 4 Metal Block 1, 4 Glass Block, 4 Circuit Board, 1 Component Kit |
| **Navigation Unit** | Touch screen for the dashboard: live map, routes along the real roads, and every switch of the other parts. All of it goes through the BCM. | 4 Metal Block 1, 4 Glass Block, 6 Circuit Board, 1 Component Kit |

Every recipe is unlocked from the start in every Craftbot, the Portable Craftbot included.

![The guide lines bend with the steering](docs/camera.jpg)

## Setting it up

1. Put the BCM and the parts on your vehicle, facing where they should look.
2. With the Connect Tool, drag from the BCM to each part. For ACC, also drag from
   it to Front Assist and to the Multi-Function Camera.
3. Press **E** on the BCM, put in batteries, choose keys and distances.

![The BCM window](docs/bcm.jpg)

Keys while driving: **B** camera, **K** cruise on/off, **L** back to the last speed,
**Up / Down** speed, **Right** distance, **M** the Navigation Unit enlarged. All can be changed in the BCM.

![ACC following blocks that drive ahead](docs/acc.jpg)

![Hill Assist holds the car on a slope](docs/hill.jpg)

## The Navigation Unit

![The Navigation Unit shows the road you are on](docs/nav.jpg)

Put it where you can see it from the seat, screen towards you, and hook it to the BCM.
**In the seat, look at a key on the screen and click the left mouse button.** On foot
it is **E**. **M** opens the same screen enlarged, useful in third person.

- **Map**: your surroundings with the world's real roads. With a destination it shows the next turn, the distance and the time left, and plans again when you leave the route.
- **Places**: save where you are under a name, pick the nearest Trader, Mechanic Station, Warehouse and so on, or drive to one of your Beacons.
- **Cruise**, **Assist** and **Vehicle**: set the cruise speed and distance, switch the driving aids, open the camera, change units.
- When you back up to something, the parking picture opens by itself.

Everybody sees the same page, and a passenger can use it too. Saved places stay in the unit.

## Batteries

The tray holds 10. One battery lasts about 9 minutes of driving with every part
hooked up and 30 with the BCM alone. Without anybody in the seat nothing is used.
When they are empty, every part stops.

## Good to know

- Works with engines. Vehicles without engines (thrusters and so on) are pushed by the BCM itself, which uses more power.
- Hill Assist works from about 4 degrees of slope, uphill and downhill, forwards and in reverse. It lets go after 5 seconds or as soon as you press W or S. After that it waits until you have driven again.
- Routes follow the roads as far as they help and go straight across country for the rest. In worlds without roads, such as caves, the arrow points straight to the place.
- With [SMJobsSystem](https://github.com/CazymirTM/SMJobsSystem) installed, **B** is also the key of its third skill. Change one of the two: here in the BCM, there in the jobs menu under Settings.
- Front Assist can't beat physics: heavy, very fast or slippery vehicles can still hit something.
- Co-op has not been tested. Everybody needs the mod.
- Take the parts off before you uninstall.

Made with the help of AI (Claude; textures with ComfyUI, models in Blender).
Closed-source freeware, see [LICENSE](LICENSE). Not affiliated with or endorsed by Axolot Games.
