# How to use Inferno3D

The first thing you will see after launching Inferno3D is the main screen.
Here you can configure your fire simulation:

![The main screen](https://github.com/krokoschlange/Inferno3D/blob/screenshots/main_screen.png)

Let's start with what is already there.
In the center you can see a running fire simulation.
Use the following for navigating the 3D view:
* Mouse Wheel: Zoom
* Middle Mouse + Drag: Rotate the view
* Shit + Middle Mouse + Drag: Shift the view

***

Around the simulation you can see two white boxes.
The bigger one shows the simulation domain - the simulation is limited to this box.
The smaller box shows the position and size of the rendering camera, more on that later.

On the left you can see a list of sources.
Sources continuously add smoke and fuel to the simulation.
In the sources list, you can:
* add additional sources with the "Add Source" button on the bottom of the source list.
* remove sources by right-clicking into the source list and selecting delete or by pressing the Delete key.
* rename sources by double-clicking their name or using the right-click menu.
* duplicate selected sources with Ctrl+D or using the right click menu. 

For now there is only one source in the simulation, named "Source".
This source should be already selected.
If not, click on its name or directly on the source in the 3D view to select it.
With a source selected, you can adjust its properties in the panel on the right:

1. The position is the center of the source. You can adjust it using the number fields in the panel or drag the arrows in the 3D view.
2. The radius is the size of the source. Smoke and fuel will spawn within this radius.
3. The edge property can be used to make the source appear smoother. A lower value means that less smoke and fuel will be spawned close to the edge of the radius.
4. The smoke rate is the amount of smoke spawned per time. Sources with a larger radius require a larger smoke rate to achieve the same smoke density.
5. Same as smoke rate, but for fuel.
6. Explode adds radial velocity outwards for the source, resulting in an explosion-like fireball effect.
7. Velocity determines the initial velocity of the fire and smoke. This is added on top of the radial velocity from explode.
8. Usually, if a source does not spawn any smoke or fuel (i.e. smoke rate and fuel rate are zero), it will not add any velocity to the simulation. Use Air Vel Factor to add velocity to the empty air. Useful for adding wind which moves smoke from another source.


***

The panel on the left also has a Simulation tab.
Use this tab to adjust the parameters of the simulation:

1. Resolution of the simulation. Higher resolution means more detail, but also higher computational cost. Since the camera is looking in z-direction you can try to reduce the z-resolution without impacting visual quality as long as you are not cutting off your simulation.
2. Cell size is the size of one "pixel" of the simulation. The entire simulation has a size of `Resolution * Cell Size`
3. Jacobi Iterations: How many diffusion iterations the simulation runs per frame. Higher values lead to better looking results at the cost of performance.
4. Delta Time: the length of one simulation time step. Higher values lead to faster moving smoke but decreased simulation accuracy.
5. Dissipation: How quickly smoke dissipates. A value of zero means smoke disappears instantly, a value of one means smoke never disappears.
6. Vorticity: Higher values introduce additional turbulence to the simulation.
7. Burn Rate: How quickly fuel burns. A value of one means fuel combusts instantly.
8. Smoke Rate: How much smoke is created during combustion.
9. Burn Temp: Temperature of the burning fuel. Affects buoyancy and color of the flame.
10. Cool Rate: How quickly the temperature drops outside flames.
11. Buoyancy: How much higher-temperature air is pulled upwards.
12. Up Vector: Which way is up for buoyancy. Since you cannot rotate the camera, use this instead.


***

The Rendering tab on the right allows you to set options for the spritesheet generation as well as how the fire and smoke looks:

1. Resolution: resolution of one frame of the spritesheet. Do not confuse this with the simulation resolution.
2. Camera Offset: moves the camera for rendering the spritesheet relative to the simulation.
3. Camera scale: scales the camera for rendering the spritesheet

4. Smoke Color: Albedo Color of the smoke.
5. Scatter Factor: How much the smoke scatters light.
6. Emission: How much flames and glowing smoke emit light.
7. Emission Gradient Adjustment: This is gradient from 0°C to 10000°C defines the color of flames. It is a standard blackbody radiation gradient by default.
8. Light Direction: Direction of the light illuminating the smoke.
9. Light: Color and intensity of the light illuminating the smoke. Use the "Raw" mode of the color picker to make the light intensity go above one.
10. Ambient Light: Color and intensity of ambient light.

11. Normal Strength: Strength of the normal map of the spritesheet.
12. Normal Smoothness: Higher values smooth the normal map of the spritesheet.
13. Velocity Strength: Strength of the velocity/flow map of the spritesheet.


***

![The Sprite Sheet Screen](https://github.com/krokoschlange/Inferno3D/blob/screenshots/spritesheet_screen.png)

At the top of the window you can switch to the spritesheet screen.
Here you can render and export your spritesheets.

On the left you can adjust how many rows and columns your sprite sheet has.
Usually, you would not render every simulation frame to the sprite sheet.
With the Skip Frame setting, you can control how many simulation frames are skipped.

When you are ready, press the Render button.
You will see the spritesheet getting filled.
Once it is done, you can view the different images created by using the dropdown menu at the top.
If you are satisfied with your result, press the Export button to export the images as png.

> Note: the file name you give will be extended for the different images: `filename_combined.png` for the combined render, `filename_albedo.png` for the albedo image etc.

## Animations
TODO