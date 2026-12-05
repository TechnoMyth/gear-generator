# Gear Generator user guide

Gear Generator makes gears procedurally in Unity 6.3 and later. This guide covers creating and shaping gears, linking
them into trains, planetary gear sets, attaching things to gears, baking for shipping, the settings, the scripting API,
render pipelines and materials, and the Showcase sample.

Distances are in metres and angles in degrees.

![The Showcase sample's skeleton clock: an eight-gear train turning the hour, minute and seconds hands](Images/Clock.jpg)

## Contents

- [Getting started](#getting-started)
- [Gear shapes](#gear-shapes)
- [Making gears mesh](#making-gears-mesh)
- [Gear trains](#gear-trains)
- [Planetary gear sets](#planetary-gear-sets)
- [Attaching things to gears](#attaching-things-to-gears)
- [Baking](#baking)
- [Project settings](#project-settings)
- [Scripting](#scripting)
- [Render pipelines and materials](#render-pipelines-and-materials)
- [The Showcase sample](#the-showcase-sample)
- [Platforms](#platforms)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [Version history](#version-history)

## Getting started

1. Install the package from the Asset Store through the **Package Manager** (**Window > Package Manager > My
   Assets**). It needs Unity 6.3 LTS or later and has no dependencies.
2. Create a gear with **GameObject > TechnoMyth > Gear Generator** (also on the Hierarchy's **+** and right-click
   menus): **Gear**, **Ring Gear**, **Spoked Gear**, **Spokes** or **Planetary Gear Set**. To give an existing
   GameObject a gear, add the **Gear** component instead; everything below applies to both.
3. Select it and set the shape in the Inspector. The gear regenerates as you edit.

![The Gear Generator entries in the GameObject menu](Images/GameObjectMenu.png)

![A driven spoked gear's shape and Gear Train settings in the Inspector](Images/Inspector.png)

A gear is made of three GameObjects:

| GameObject | What it does |
|---|---|
| The gear (with the **Gear** component) | Never turns. Place, rotate and scale it freely |
| **Socket**, its child | Turns with the teeth. Parent things here to turn them with the gear |
| **Mesh**, under Socket | Holds the Mesh Filter, Mesh Renderer and, once baked, the Mesh Collider |

The gear's axis is its local **+Y**, and its teeth lie in its XZ plane. Clicking a gear in the Scene view selects the
gear, not its Mesh child.

## Gear shapes

![One of each shape and style: spur, spoked, ring, spokes, skewed, conical, and few deep teeth](Images/Gallery.jpg)

**Shape** chooses the type:

| Shape | What it makes |
|---|---|
| **Gear** | A spur gear with a hole in the middle |
| **Ring Gear** | An internal gear: teeth on the inside of a ring. Gears turn inside it |
| **Spoked Gear** | A gear rim joined to a hub by spokes |
| **Spokes** | A hub and spokes with no teeth, e.g. a carrier arm or a wheel |

### Gear options

These apply to Gear, Ring Gear and Spoked Gear.

| Setting | Meaning |
|---|---|
| **Radius** | Pitch radius: where the teeth of two meshing gears touch. For a ring gear, the radius of its teeth's pitch circle |
| **Thickness** | Depth of the gear along its axis |
| **Number Of Teeth** | 1 to 4096 |
| **Addendum** | How far the teeth reach beyond the pitch radius |
| **Dedendum** | How far the gaps between teeth go inside the pitch radius |
| **Base** | Width of solid material inside the tooth roots: to the hole for a gear, to the outer edge for a ring gear, to the spokes for a spoked gear. With conical teeth, this is its width on the near face |
| **Pressure Angle** | Slope of the tooth flanks, 0 to 60. 20 is standard |
| **Skew Angle** | Twists the teeth along the thickness, like a helical gear |
| **Conical Angle** | Tapers the teeth towards the far face, like a bevel gear, while the hole (or a ring gear's outer edge) stays straight. -80 to 80 |
| **Bevel** | Rounds the edges of the faces. Capped to fit the shape, with a warning |

For gears to mesh, the teeth need a common size, the **module**: pitch diameter divided by number of teeth
(`2 × Radius / Number Of Teeth`). The Inspector shows each gear's module below its shape. Standard proportions are
**Addendum = module** and **Dedendum = 1.25 × module**. With a module of 0.04, a 20-tooth gear has a radius of 0.4.

Sizes are measured on the gear's near face, its -Y side. Conical Angle narrows the teeth towards the far, +Y face, so
the rim between the tooth roots and the hole gets thinner by `Thickness × tan(Conical Angle)` there; a negative angle
widens the teeth instead.

**Half Tooth Rotation** turns the teeth by half a tooth, which sometimes lines a gear up with a neighbour by eye. It's
ignored for driven gears, whose teeth are lined up with their driver automatically.

### Spoke options

These apply to Spokes and Spoked Gear.

| Setting | Meaning |
|---|---|
| **Hub Radius** | Radius of the hole at the centre of the hub |
| **Radius** | Outer radius of the hub, where the spokes start |
| **Thickness** | Depth of the hub and spokes |
| **Spoke Count** | Number of spokes |
| **Spoke Width** | Width of each spoke where it meets the hub |
| **Spoke Length** | Length of each spoke, measured out from the hub. For a spoked gear, **Auto Spoke Length** sizes the spokes to reach the rim instead |
| **Spoke Taper** | Angle each side of a spoke leans inward; negative values flare outward |
| **Bevel** | Rounds the edges |

### When a shape can't be generated

If the settings can't make a valid shape, for example a hole with a negative radius, the gear shows a message at the
top of its Inspector saying which setting to change, and has no mesh until it's fixed. The usual causes:

![The message for a gear with a Base of zero](Images/Problems.png)

- **"Base must be greater than zero"**: with no base, the tooth gaps reach the hole (or a ring gear's outer edge)
  and the teeth come apart.
- **"Radius - Dedendum - Base must be greater than zero"**: the teeth and base leave no room for the hole. Reduce
  Base or Dedendum, or increase Radius.
- **"Base is too small for this ConicalAngle"**: the cone thins the rim towards the far face until it vanishes.
  Increase Base, or reduce Conical Angle or Thickness.
- **"the teeth's tips are too narrow for this many teeth"**: the tooth sides would cross at the tips, usually because
  Addendum is large for the tooth count. Use standard proportions (Addendum = module), or reduce Pressure Angle.
- **"SpokeWidth is too large"**: neighbouring spokes would overlap at the hub. Narrow them or use fewer.
- **"SpokeTaper is too large"**: the spokes taper to nothing before their full length.

## Making gears mesh

Two gears mesh when:

- their axes are parallel (they face the same way or opposite ways);
- they have the same module, to within 1%;
- their centres are the right distance apart, to within a tenth of the module: the sum of their radii for two
  ordinary gears, or the ring's radius minus the pinion's for a gear inside a ring gear;
- they overlap along their axes, so the teeth can touch;
- if their teeth are skewed, the skews match: Skew Angle twists a gear's far face, so a meshing gear needs a skew
  scaled by the tooth ratio (and thickness), the opposite way for two ordinary gears and the same way for a gear inside
  a ring gear. The link check tells you the value to use.

Gears on the same shaft (a compound gear) share an axis and can sit at any depth along it.

You don't need to line the teeth up. Once gears are linked in a train, each driven gear is turned so its teeth fall
into its driver's gaps.

Gears are measured in their GameObject's scale, so a gear scaled to 2 meshes like one with twice the radius. Keep
scales uniform.

## Gear trains

A gear train is a driver and the gears it turns. Every gear has a **Gear Train** section in its Inspector.

![A gear train with external, same-shaft and internal couplings](Images/GearTrain.jpg)

### Drivers

A gear with nothing in **Driven By** is a driver.

| Setting | Meaning |
|---|---|
| **Rotation Speed (RPM)** | Revolutions per minute. Positive turns clockwise as seen from the gear's +Y side. 0 holds the train still |
| **Phase Offset** | Extra rotation, in degrees |
| **Preview In Editor** | Turn the driver, and everything it drives, in the Scene view. Previewing doesn't modify the scene |

Trains turn in Play mode whatever Preview In Editor is set to.

### Driven gears

| Setting | Meaning |
|---|---|
| **Driven By** | The gear that turns this one, in the same scene |
| **Coupling** | How it connects to its driver (below) |
| **Phase Offset** | Extra rotation on top of the automatic phase. Leave at 0 unless you want the teeth deliberately out of line |

| Coupling | Use it for | It turns |
|---|---|---|
| **External** | Two ordinary gears with touching teeth | The opposite way, at driver teeth / driven teeth |
| **Internal** | A gear inside a ring gear, either driving the other | The same way, at driver teeth / driven teeth |
| **Same Shaft** | Gears fixed to one axle, including spokes | Exactly with its driver |

A driven gear's angle is always worked out from its driver's, never accumulated, so long trains never drift out of
mesh. If a gear faces the opposite way to its driver, it turns the other way about its own axis, as a real one would.

### Linking gears automatically

Select the gears and click **Link Meshing Gears** in the Inspector, or use **Tools > Gear Generator > Link Meshing
Gears** or the Gear component's context menu. Starting from the selected gears that are already drivers with a
Rotation Speed (or the first selected gear), it follows every pair that is placed to mesh, and sets Driven By and
Coupling: External for touching gears, Internal for a gear in a ring gear, and Same Shaft for gears on one axle. It
never links a gear to one it drives, so linking again, in any order, can't make a loop. The Scene view and Console report
how many gears now turn together and any selected gears it couldn't reach; check their positions and modules.

### Checking links

Each driven gear checks its link as you edit. A problem appears in a message at the top of the gear's Inspector,
prefixed "Gear train:". The checks are:

| Message | Fix |
|---|---|
| its axis isn't parallel to its driver's | Rotate one gear so they face the same or opposite ways |
| it isn't on its driver's axle | For Same Shaft, move it onto the driver's axis |
| its module differs from its driver's | Change Radius or Number Of Teeth so the modules match |
| it is X from its driver's centre but should be Y to mesh | Move it to the distance shown |
| it doesn't overlap its driver along their axes | Move it along its axis until the teeth overlap |
| its Skew Angle is X but should be Y | Set its Skew Angle to the value shown |
| a ring gear meshes on the inside; use Internal coupling | Change Coupling to Internal |
| Internal coupling needs one ring gear and one ordinary gear | Use External, or make one of them a ring gear |
| spokes have no teeth to mesh with; use Same Shaft coupling | Spokes can only share a shaft |
| planet gears move around the carrier, so they can't drive other gears | Drive from the planetary set's sun or ring instead |
| Driven By doesn't name another gear | Pick the driver again; it may have been deleted |
| it is driven by a loop of Driven By links | Break the loop: one gear in it must be a driver |

A gear with a link problem still turns with its driver at the right ratio; only the meshing is wrong.

## Planetary gear sets

Create a **Planetary Gear Set** for a sun gear, planets on a carrier and a ring gear, all meshing.

![A planetary gear set, with a spokes-only arm parented to its Carrier](Images/Planetary.jpg)

| Setting | Meaning |
|---|---|
| **Sun Gear Teeth**, **Planet Gear Teeth** | The ring's teeth follow: sun + 2 × planet |
| **Number Of Planets** | 1 to 32. They're spaced as evenly as their teeth allow |
| **Module** | Tooth size, shared by every gear in the set |
| **Input Gear** | The member that's driven: Sun, Carrier or Ring |
| **Fixed Gear** | The member held still |
| **Rotation Speed** | Speed of the input in revolutions per minute |
| **Rotate** | Turn the set in Play mode |
| **Preview In Editor** | Turn the set in the Scene view |
| **Thickness**, **Addendum**, **Dedendum**, **Base**, **Pressure Angle**, **Bevel** | As for gears |
| **Skew Angle** | Skew of the sun's teeth. The planets and ring are skewed to match automatically |
| **Sun / Planet / Ring Gear Material** | Materials for each member |

The set creates its members as children: **Sun**, **Ring** and **Carrier**, with **Planet1** onwards under the
Carrier. Each gear is an ordinary Gear, so it has its own Socket. Change the set's settings rather than the members':
the set rebuilds them when its settings change.

The other members turn at the speeds given by the planetary gear equation. The `speeds` property returns them, and
`PlanetaryGearSet.SolveSpeeds` works them out for any tooth counts.

Ordinary gears can be driven by the set's **Sun** or **Ring**, like any other gear: drag that member into their
Driven By. Planets can't drive other gears, because they travel round the carrier.

## Attaching things to gears

The gear's own GameObject never turns, so anything parented to it stays still. That's useful for brackets and
housings. To make something turn with a gear, parent it to a socket:

- **Gears** turn their **Socket** child with the teeth.
- **Planetary gear sets** turn the **Socket** of the Sun, Ring and each planet, and the **Carrier** itself. A thing on
  a planet's Socket spins with the planet and travels round with the carrier.

The socket follows the teeth exactly, like a mark painted on the gear. If you move or relink a gear, its teeth are
re-phased to mesh with the new driver, and anything on its socket turns with them; set attached things' angles last.

Don't move, rename or delete the Socket and Mesh children: the gear finds them by name and recreates them if they're
missing.

## Baking

A gear generates its mesh when it's enabled. That's convenient while you edit, but costs time when a scene loads, so
for shipping, gears should be **baked**: saved as mesh assets that load like any other.

![The Gear Generator section of the Tools menu](Images/ToolsMenu.png)

- **Tools > Gear Generator > Bake All Gears in Open Scenes** bakes every gear that isn't baked or is out of date.
- **Bake Selected Gears**, the **Bake** entry on the Gear and Planetary Gear Set context menus, and the **Bake**
  button in a gear's **Baking** foldout bake just those gears.
- **Rebuild Baked Gear Meshes in Open Scenes** rebuilds the existing meshes, e.g. after changing the collision or
  lightmap UV settings.
- **Delete Unused Baked Gear Meshes** finds baked meshes in the bake folder that no scene, prefab or other asset uses,
  lists them and deletes them once you confirm. Only meshes with baked-mesh names are considered; other assets in the
  folder are left alone.

Baked meshes are named after their shape, such as `Gear_24T_0123456789ABCDEF`. Gears that differ only in size share
one mesh, scaled to fit. When you change a gear's shape, it generates again until you rebake; the old mesh stays until
you delete it. Save the scene after baking: the gears' links to their meshes are saved with it.

Baked meshes have lightmap UVs (if enabled) and the collision chosen in the [project settings](#project-settings).
The collision is a **Mesh Collider** on the gear's Mesh child, turned on only while the bake is current. Set the Mesh
child's layer to control what it collides with.

### Unbaked gears at runtime

An unbaked or out-of-date gear still works in a build: it generates its mesh when it's enabled and logs a warning once
per shape, *"gear mesh generated at runtime"*. Generated meshes have no collision. Saving a scene with unbaked gears
warns about them in the Console (see **On Save Behaviour**).

Builds without a graphics device, such as dedicated servers and batch mode, never generate meshes. Gear trains still
turn there, so game logic based on gear angles works.

## Project settings

**Edit > Project Settings > Gear Generator**:

| Setting | Meaning |
|---|---|
| **Bake Folder** | Folder for baked meshes, inside Assets. Default `Assets/GearGenerator/Meshes` |
| **On Save Behaviour** | When a scene is saved with unbaked gears: **Warn** lists them in the Console, **Auto Bake** bakes them, **Off** does nothing |
| **Baked Collision** | **Simple**: a solid cylinder at the tooth roots, filling any hole, or a ring at a ring gear's tooth roots; never blocks neighbouring teeth, and a gear's cylinder also works on a moving Rigidbody. **Exact**: the gear's own triangles; more expensive, and can't be used on a non-kinematic Rigidbody. **None** |
| **Generate Lightmap UVs** | Give baked meshes a second UV set for baked lighting |

Collision and lightmap UVs apply to meshes baked afterwards. Use **Rebuild Baked Gear Meshes in Open Scenes** to
update existing ones. The settings are saved in `ProjectSettings/GearGeneratorSettings.asset`.

## Scripting

Everything is in the `TechnoMyth.GearGenerator` namespace (the `TechnoMyth.GearGenerator` assembly).

### Gear

| Member | Use |
|---|---|
| `shape` | Read or change the whole shape (a `GearShape`) |
| `material`, `halfToothRotation` | Appearance |
| `socket`, `meshRenderer`, `meshFilter` | The Socket transform and the Mesh child's components |
| `numberOfTeeth`, `module` | Tooth count (or spoke count), and module |
| `problems`, `hasProblems` | Generation and link problems as text, and whether there are any |
| `UpdateMesh()` | Regenerate or re-apply the mesh now |
| `meshHash`, `isBakedMeshCurrent` | The shape's mesh identifier, and whether the baked mesh matches it |
| `rotationSpeed` | A driver's speed in RPM |
| `SetDriveAngle(angle)` | Turn a driver to an angle; everything it drives follows. Works in `Start` |
| `gearAngle` | How far the gear has turned about its own axis |
| `drivenBy`, `coupling`, `SetDrivenBy(driver, coupling)` | Read or change links at runtime. `SetDrivenBy(null)` makes the gear a driver |
| `driver`, `trainDriver` | The gear driving this one, and the gear at the top of its train, whose speed and drive angle turn it (itself if nothing drives it) |
| `phaseOffset`, `previewInEditor` | As in the Inspector |
| `meshUpdated` | Event raised after the gear's mesh changes |

For example, to start a clock at the current time, call `SetDriveAngle` on its seconds driver in `Start` with
`((hour % 12) × 3600 + minute × 60 + second) × 6`. The Showcase's `ShowcaseClock` script does exactly this.

To let a player crank a mechanism by grabbing any of its gears, use `trainDriver` on the gear they grabbed and set
`rotationSpeed` or call `SetDriveAngle` on the result.

### PlanetaryGearSet

`sunGear`, `ringGear`, `planetGears` and `carrier` return the members. `speeds`, `SolveSpeeds`,
`GetPlanetPlacement`, `ringGearTeeth` and `GetPitchRadius` do the maths. Its settings are properties with the same
names as in the Inspector.

### Meshes

For your own meshes, `GearMeshes.GenerateShapeMesh(shape, mesh)` fills a `Mesh` with a gear shape and returns a
`GearGenerationResult` with any errors and warnings. `GearShape.Default` and `GearShape.Of(type)` give starting
shapes.

### Turning

`GearTrainManager` turns every train after the `Update` phase of each frame, using `Time.deltaTime`, so trains follow
the time scale and stop when the game is paused.

## Render pipelines and materials

Gears work in **URP**, **HDRP** and the **Built-in Render Pipeline**. A new gear uses the active pipeline's default
material; give it any material through its Mesh child's **Mesh Renderer**, or the `material` property.

Gear meshes have UVs laid out evenly across their faces and walls, so tiling textures and noise turn with the gear.

The Showcase sample has aged-metal materials for each pipeline: **Brass**, **Bronze**, **Copper**, **Steel**,
**Blued Steel** and **Wood**. Their tarnish, patina and grain are baked into their textures, so they use each
pipeline's standard Lit (or Standard) shader and can be copied into your project.

## The Showcase sample

Import it from the Package Manager: select **Gear Generator**, open the **Samples** tab and click **Import** next to
**Showcase**. It's copied to `Assets/Samples/Gear Generator`. Open the scene for your render pipeline:

| Pipeline | Scene |
|---|---|
| URP | `URP/Showcase URP` |
| HDRP | `HDRP/Showcase HDRP` |
| Built-in | `BuiltIn/Showcase Built-in` |

The other pipelines' folders aren't used and can be deleted. The scenes have:

- **Skeleton clock**: an eight-gear train turns the seconds, minute and hour hands, which are parented to their
  gears' Sockets. `ShowcaseClock` starts it at the current time; it then runs at 60 times normal speed. Set its
  **Speedup** to 1 for real time.
- **Planetary gear set**: the sun drives and the ring is fixed. A spokes-only arm parented to the Carrier turns with
  the carrier.
- **Gear train**: external, same-shaft and internal couplings.
- **Shapes and styles**: one of each shape and style.

The gears preview in the Scene view as soon as the scene opens. In Play mode, press **1** to **5** to move between
the stations, or **Tab** for the next one. All the gears are baked.

## Platforms

The package is C# only, with no native libraries or platform-specific code, so it runs wherever Unity does. The
editor tools need Unity 6.3 LTS or later.

## Limitations

- **Moving or relinking a gear re-phases its teeth.** Anything on its socket turns with them, so set attached things'
  angles after the gears are in place.
- **Driven By only links gears in the same scene,** because Unity can't save references between scenes.
- **Generated (unbaked) meshes have no collision.** Bake gears that need collision.
- **Gear teeth are for looks.** Gears don't push each other physically; trains are turned by `GearTrainManager`.

## Troubleshooting

**A gear is invisible.** Check the message at the top of its Inspector: the shape may be invalid. Also check its
Mesh child's Mesh Renderer is enabled.

**Two gears clash or turn the wrong way.** Make sure the driven gear's Coupling matches how they meet, and look for a
"Gear train:" message in its Inspector.

**Something parented to a gear doesn't turn.** Parent it to the gear's **Socket** child, not the gear itself.

**"gear mesh generated at runtime" in the Console.** A gear wasn't baked, or its shape changed after baking. Use
**Bake All Gears in Open Scenes** and save.

**A baked gear looks wrong after updating the package.** Use **Rebuild Baked Gear Meshes in Open Scenes**.

**Gears turn in the Scene view when I don't want them to.** Turn off the driver's **Preview In Editor**.

## Support

Report bugs and ask questions on the [issue tracker](https://github.com/TechnoMyth/gear-generator/issues). Please
say you're using Unity, and include your Unity version, render pipeline and, for a gear that won't generate or mesh,
the message in its Inspector. The latest version of this guide is at
[docs.technomyth.com/gear-generator/unity/](https://docs.technomyth.com/gear-generator/unity/).

## Version history

**1.0.0**: first release.
