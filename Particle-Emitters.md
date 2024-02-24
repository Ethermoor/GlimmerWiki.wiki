Particle emitters are what you can use to actually define a specific effect. They are a way to define how, when, where, and how many particles to spawn in a given effect. Emitters are comprised of a **mode** and a **shape**.

## Emitter Mode
There are two modes available for particle emitters: `ONCE` and `LOOPING`. Like their names suggest, the `ONCE` mode will simply fire the particle emitter once and then destroy it; whereas the `LOOPING` mode allows you to fire the emitter multiple times for a specified duration with a specified delay between fires. 

## Shape
The shape of the emitter controls the area where the particles can spawn. Currently the following shapes are available: `BOX` and `SPHERE`. You can control the size and offsets of the shape, and also choose to spawn the particles only on the surface of the shape.

