Particle emitters are what you can use to actually define a specific effect. They are a way to define how, when, where, and how many particles to spawn in a given effect. Emitters are comprised of a **mode** and a **shape**.

## Emitter Mode
There are two modes available for particle emitters: `ONCE` and `LOOPING`. Like their names suggest, the `ONCE` mode will simply fire the particle emitter once and then destroy it; whereas the `LOOPING` mode allows you to fire the emitter multiple times for a specified duration with a specified delay between fires. 

## Shape
The shape of the emitter controls the area where the particles can spawn. Currently the following shapes are available: `BOX` and `SPHERE`. You can control the size and offsets of the shape, and also choose to spawn the particles only on the surface of the shape.

## Blueprint

> Dot notation indicates a sub JSON object, for example: "mode.type" refers to a field "type" contained within the JSON object "mode"

| Field | Type | Required | Default | Description | 
| ----- | ---- | -------- | ------- | ----------- |
| particle | String | ✔️ | N/A | The name of the blueprint file of the particle to emit |
| amount | Integer | ✔️ | N/A | The number of particles to emit at once | 
| mode | JSON Object | ✔️ | N/A | JSON Object containing information about emitter mode |
| mode.type | `ONCE` or `LOOPING` | ✔️ | N/A | The emitter mode type, see above | 
| mode.lifetime | Double | Required when mode is `LOOPING` | N/A | The lifetime of the emitter, i.e how long it lasts (in seconds) |
| mode.delay | Double | Required when mode is `LOOPING` | N/A | The delay in between the emitter firing/emitting (in seconds) |
| shape | JSON Object | ✔️ | N/A | JSON Object containing information about emitter shape | 
| shape.type | String | ✔️ | N/A | The type of the shape, currently available: `BOX` and `SPHERE` |
| shape.sizeX | Double | ❌ | 1.0 | The X size of the shape |
| shape.sizeY | Double | ❌ | 1.0 | The Y size of the shape |
| shape.sizeZ | Double | ❌ | 1.0 | The Z size of the shape |
| shape.radius | Double | ❌ | 1.0 | The radius of the sphere when shape type is `SPHERE` |
| shape.surface | Boolean (true/false) | ❌ | false | Whether or not to spawn the particles only on the surface of the shape. Currently only works for `SPHERE` type |
| shape.offsetX | Double | ❌ | 0.0 | The X offset to display the particles at |
| shape.offsetY | Double | ❌ | 0.0 | The Y offset to display the particles at |
| shape.offsetZ | Double | ❌ | 0.0 | The Z offset to display the particles at |

## Example

```
{
	"blueprint": "EMITTER",
	"particle": "splash_particle",
	"amount": 25,
	"mode": {
		"type": "LOOPING",
		"lifetime": 30.0,
		"delay": 1.0
	},
	"shape": {
		"type": "SPHERE",
                "surface": true,
		"radius": 2.5,
                "offsetX": 0.0,
                "offsetY": 0.0,
                "offsetZ": 0.0
	}
}
```