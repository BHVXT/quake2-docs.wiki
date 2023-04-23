aka SV_Trace

# Definition
`trace_t SV_Trace (vec3_t start, vec3_t mins, vec3_t maxs, vec3_t end, edict_t *passedict, int contentmask)`

## Arguments
WIP

# Function
WIP
* if `mins` and/or `maxs` are not set, the engine will set it to `vec3_origin` (i.e. the origin of the worldspawn - 0 0 0)
* Calls [[CM_BoxTrace]].