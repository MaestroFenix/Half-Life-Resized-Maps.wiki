* LDR
* Soften Cosine
* Final
* Reflectivity Scale 1.75
* Lights File lights_anomalous_materials.rad

Note: for some reason if you use the Cubemaps option with Compile Pal X on this map, **it will not build them correctly**.

Make sure to build them manually by typing the following commands:

1. sv_cheats 1
1. mat_specular 0
1. mat_hdr_level 0
1. map hls02amrl
1. host_timescale 0.1
1. buildcubemaps

After it is done, **restart** the game / mod.