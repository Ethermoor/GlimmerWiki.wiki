Glimmer currently only has support for MythicMobs, if you want to request support for a specific plugin then ask on the [official Discord server!](https://discord.gg/HKfvKHGX)

# Mythic Mobs

## Mechanics

| Name | Arguments | Targetter |
| ---- | --------- | --------- |
| effect:glimmer:emit | blueprint/bp/emitter (String), particle (String), amount (Integer), audience ([See this](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Effects#audience)) | Entity or Location |
| effect:glimmer:particle | blueprint/bp/particle (String), amount (Integer), sizeX or sX (double), sizeY or sY (double), sizeZ or sZ (double), offsetX or oX (double), offsetY or oY (double), offsetZ or oZ (double), radius (double), surface (boolean), shape (`BOX` or `SPHERE`), text (String), audience ([See this](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Effects#audience)) | Entity or Location |

### Example Usage
`effect:glimmer:emit{bp=emitter; particle=particle; amount=1; audience=Nearby} @SelfLocation ~onTimer:2`

`effect:glimmer:particle{bp=text_particle; amount=1; text=HELLO; sX=0.5; sY=0.5; sZ=0.5; audience=Nearby} @SelfLocation ~onTimer:2`

`effect:glimmer:particle{bp=sparks_particle; shape=SPHERE; radius=1.0; surface=true; amount=20; audience=Nearby} @SelfLocation{y=2} ~onTimer:2`
