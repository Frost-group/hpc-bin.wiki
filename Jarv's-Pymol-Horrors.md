# Use and abuse of Pymol

Pymol Uses and Abuses
` set orthoscopic, on ` - no silly perspective distortions

` set spec_reflect, 0.0 ` - turn off specular reflections (shiny ness), makes a very nice flat colour aesthetic for spheres

` set light_count, 0 ` - set number of directed lights to zero, therefore no shadows (also speeds ray trace)

` set ambient 0.6 ; set direct 0.4 ` - play with mix of ambient and direct light. Fully ambient and your spheres are glowing and you can't see the edges

` show spheres ` - the way to solid state joy; show vdW spheres for your atoms

# Ray tracing

` set antialias, 2 ` - maximum anti-alias for ray tracing

` bg_color white ` - white background for publication; requires anti-alias + ray trace to avoid jaggies

` ray 2048, 1524 ; save raytrace.png ` - large poster / slide friendly ray trace & immediately save, to avoid risking disrupting Pymol with an inconsiderate mouse move while it's raytracing
