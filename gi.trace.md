aka SV_Trace

# Definition
`trace_t SV_Trace (vec3_t start, vec3_t mins, vec3_t maxs, vec3_t end, edict_t *passedict, int contentmask)`

## Arguments
* **start:** Defines the point to start the trace.
* **mins:** WIP
* **maxs:** WIP
* **end:** Defines the point to end the trace.
* **passedict:** WIP
* **contentmask:** Defines a content mask type to stop at.
  * MASK_ALL - all content flags
  * MASK_SOLID - content flag SOLID and WINDOW
  * MASK_PLAYERSOLID - content flag SOLID, PLAYERCLIP, WINDOW, and MONSTER
  * MASK_DEADSOLID - content flag SOLID, PLAYERCLIP, and WINDOW
  * MASK_MONSTERSOLID - content flag SOLID, MONSTERCLIP, WINDOW, and MONSTER
  * MASK_WATER - content flag WATER, LAVA, and SLIME
  * MASK_OPAQUE - content flag SOLID, LAVA, and SLIME
  * MASK_SHOT - content flag SOLID, MONSTER, WINDOW, and DEADMONSTER
  * MASK_CURRENT	- all CURRENT content flags

# Function
WIP
* if `mins` and/or `maxs` are not set, the engine will set it to `vec3_origin` (i.e. the origin of the worldspawn - 0 0 0)
* Calls [[CM_BoxTrace]].