# Pictures of the onboarding

Rendered by us with Blender from `tool/onboarding_film/`. Everything is made in code except the shape of the brain, which comes from a real MRI scan, the "Colin 27" average brain (2008, 0.5 mm):

> Copyright (C) 1993–2009 Louis Collins, McConnell Brain Imaging Centre, Montreal Neurological Institute, McGill University. Permission to use, copy, modify, and distribute this software and its documentation for any purpose and without fee is hereby granted, provided that the above copyright notice appear in all copies. The authors and McGill University make no representations about the suitability of this software for any purpose. It is provided "as is" without express or implied warranty.

Source: https://www.bic.mni.mcgill.ca/ServicesAtlases/Colin27Highres

- `film.mp4`: the film (640×1388, 30 frames a second, no sound track)
- `room.webp`: its last picture without the brain
- `brain.webp`, `brain_lit.webp`: the brain, calm and with light in its folds
- `brain_shape.bin`: a rough 3D shape to turn it, format in `finish.py`

To make them again: `brain_mesh.py`, then `scenes.py` for every shot (about an hour on 4 cores), then `finish.py`. How to call them is written at the top of each file.
