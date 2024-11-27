Particles are the basic building blocks in Glimmer. A particle by itself, only defines the appearance, movement, and scaling of one individual particle in an effect. There are two types of particles in Glimmer: ITEM and TEXT. Examples are provided below.

# Item Particles
Item particles allow you to display any Minecraft item as a particle, you can specify the material, custom model data and other attributes. 

## Blueprint
These are the blueprint fields specific to `ITEM` type particles
> Dot notation indicates a sub JSON object, for example: "mode.type" refers to a field "type" contained within the JSON object "mode"

| Field | Type | Required | Default | Description |
| ----- | ---- | -------- | ------- | ----------- |
| appearance | JSON Object | ✔️ | N/A | JSON Object containing information about the particle's appearance |
| appearance.mode | String | ✔️ | N/A | The appearance mode for the particle (see above). One of: `ITEM` or `TEXT` |
| appearance.material | String | ✔️ | N/A | A Spigot Material Enum value, full list [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) |
| appearance.custom_model_data | Integer | ❌ | 0 | Custom model data to apply to the item |
| appearance.color | JSON Array | ❌ | NONE | The dye color applied to the item, this is an array containing 3 values representing red, blue, and green channels respectively, on a 0-255 scale. i.e `"color": [255,0,0]` is full red. Note: Color only applies to dyeable items like leather armor! |
| gradient | JSON Object | ❌ | N/A | JSON Object containing information about a color/gradient animation |
| gradient.color | JSON Array | ✔️ | N/A | The end color in the gradient animation. Same format as appearance.color |
| gradient.duration | Double | ✔️ | N/A | The duration the animation should take to reach the target color above |
| gradient.delay | Double | ✔️ | N/A | The delay before the gradient animation should start. |

## Example
```
{
	"blueprint": "PARTICLE",
	"appearance": {	
		"mode": "ITEM",
		"material": "RED_CONCRETE",
		"size": 0.10,
		"billboard": "FIXED",
		"emissive": true,
		"view_range": 25.0
	},
	"motion": {
		"mode": "OUTWARDS",
		"speed": 7.0,
		"acceleration": [0.0,0.05,0.0]
	},
	"scale": {
		"size": 0.01,
		"delay": 0.05,
		"duration": 0.9
	},
	"lifetime": 0.85
}
```

# Text Particles
Text particles allow you to display text as a particle

## Blueprint
These are the blueprint fields specific to `TEXT` type particles
> Dot notation indicates a sub JSON object, for example: "mode.type" refers to a field "type" contained within the JSON object "mode"

| Field | Type | Required | Default | Description |
| ----- | ---- | -------- | ------- | ----------- |
| appearance | JSON Object | ✔️ | N/A | JSON Object containing information about the particle's appearance |
| appearance.mode | String | ✔️ | N/A | The appearance mode for the particle (see above). One of: `ITEM`, `IMAGE`, or `TEXT` |
| appearance.text | String | ✔️ | N/A | The text to display for the particle |
| appearance.background_color | JSON Array | ❌ | Default Minecraft | The background color of the text particle, this is an array containing 4 values representing alpha, red, blue, and green channels respectively, on a 0-255 scale. i.e `"background_color": [100,0,0,0]` is black with low opacity |
| appearance.see_through | Boolean | ❌ | false | Whether or not you can see the particle through blocks and walls |


# Blueprint
These are the blueprint fields common to all particle blueprints.

> Dot notation indicates a sub JSON object, for example: "mode.type" refers to a field "type" contained within the JSON object "mode"

| Field | Type | Required | Default | Description |
| ----- | ---- | -------- | ------- | ----------- |
| lifetime | Double | ✔️ | N/A | How long the particle is alive for before being destroyed |
| appearance | JSON Object | ✔️ | N/A | JSON Object containing information about the particle's appearance |
| appearance.mode | String | ✔️ | N/A | The appearance mode for the particle (see above). One of: `ITEM`, `IMAGE`, or `TEXT` |
| appearance.size | Double | ✔️ | N/A | The size of the particle. Minimum 0.0, maximum 100.0 | 
| appearance.billboard | String | ❌ | `CENTER` | The billboarding type of the particle, this controls how the particle rotates relative to the camera. See: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Display.Billboard.html |
| appearance.emissive | Boolean | ❌ | true | Whether or not the particle is emissive, true sets sky_light and block_light to maximum (15) | 
| appearance.sky_light | Integer | ❌ | true | Between 0-15 https://minecraft.fandom.com/wiki/Light. If value is set, overrides "emissive" | 
| appearance.block_light | Integer | ❌ | true | Between 0-15 https://minecraft.fandom.com/wiki/Light. If value is set, overrides "emissive" | 
| appearance.view_range | Double | ❌ | 25.0 | The view range of the particle (how far away it is visible from) |
| appearance.pitch | Double | ❌ | 0.0 | The pitch rotation of the particle |
| appearance.yaw | Double | ❌ | 0.0 | The yaw rotation of the particle |
| appearance.min_pitch | Double | ❌ | 0.0 | Specifies the minimum range for randomized pitch value. When both min and max are set, the rotation is randomized in the range for every particle spawn |
| appearance.max_pitch | Double | ❌ | 0.0 | Specifies the maximum range for randomized pitch value. When both min and max are set, the rotation is randomized in the range for every particle spawn |
| appearance.min_yaw | Double | ❌ | 0.0 | Specifies the minimum range for randomized yaw value. When both min and max are set, the rotation is randomized in the range for every particle spawn |
| appearance.max_yaw | Double | ❌ | 0.0 | Specifies the maximum range for randomized yaw value. When both min and max are set, the rotation is randomized in the range for every particle spawn |
| motion | JSON Object | ❌ | N/A | JSON Object containing information about the particle's motion |
| motion.mode | String | ✔️ | N/A | The motion mode to use for the particle. Available modes: `INWARDS`, `OUTWARDS` and `DIRECTION` |
| motion.direction | JSON Array | Required when motion mode is `DIRECTION` | N/A | JSON Array containing 3 doubles representing the direction vector. This vector is normalized when parsed. When used in combination with motion modes "INWARDS" or "OUTWARDS", it adds the vector as a scalar to the random direction generated |
| motion.speed | Double | ✔️ | N/A | The speed that the particle should move it, this is roughly in blocks per second |
| motion.acceleration | JSON Array | ✔️ | N/A | JSON Array containing 3 doubles representing the acceleration vector. This vector's magnitude is used as the acceleration speed |
| scale | JSON Object | ❌ | N/A | JSON Object containing information about the particle's scaling animation |
| scale.size | Double | ✔️ | N/A | The size that the particle should scale to during the animation |
| scale.duration | Double | ✔️ | N/A | The duration the animation should take to reach the target size above |
| scale.delay | Double | ✔️ | N/A | The delay before the scaling animation should start. |
| texture | JSON Object | ❌ | N/A | JSON Object containing information about the particle's texture animation |
| texture.frames | JSON Array | ✔️ | N/A | An array of integer/long custom model data values representing frames in the animation |
| texture.mode | String | ✔️ | N/A | The texture mode to use for the particle. Available modes: 'HOLD','LOOP' and 'RANDOM'. Hold will cause the animation to hold the last frame, while loop will continuously loop through the frames. Random will select a random frame at spawn and hold it. |
| texture.frame_rate | Double | ✔️ | 1.0 | The rate that the texture animation plays at, in game ticks. 1 Represents every tick, 2 is every other tick, etc. |
