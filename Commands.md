Below are the commands available with the Glimmer plugin, most of these are only useful for testing purposes when you are creating new particle effects.

# General

```
/glimmer reload
``` 
- Reloads all Glimmer blueprints from file

# Particle

```
/glimmer particle list
``` 
- Lists all of the loaded Particle blueprints

```
/glimmer particle reload
```
 - Reloads all of the Particle blueprints from file

```
/glimmer particle spawn <name> [count] [offsetX] [offsetY] [offsetZ]
``` 
- Useful testing command for spawning particles with an emitter

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| count | integer | 1 | The number of particles to spawn | 
| offsetX | double | 0.0 | The X offset to spawn the particles at | 
| offsetY | double | 0.0 | The Y offset to spawn the particles at | 
| offsetZ | double | 0.0 | The Z offset to spawn the particles at | 

# Emitter

```
/glimmer emitter list
``` 
- Lists all of the loaded Emitter blueprints

```
/glimmer emitter reload
``` 
- Reloads all of the Emitter blueprints from file

```
/glimmer emitter spawn <name>
``` 
- Useful testing command for spawning an emitter manually (spawned a couple blocks in front of the player)