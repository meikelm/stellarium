This directory contains textures for the tiled moon renderer.

File structure follows OSGeo TMS  moon_tiles/{z]/{x}/{y}alb|nml|hor.{ext}

ZL1 1/0/0 1/1/0   ZL2  2/0/0  2/1/0  2/2/0  2/3/0
    1/0/1 1/1/1        2/0/1  2/1/1  2/2/1  2/3/1
                       2/0/2  2/1/2  2/2/2  2/3/2
                       2/0/3  2/1/3  2/2/3  2/3/3

- supported zoomlevels are 1 to 3 for now.
  ZL0 textures do not reside in this directory, but are rather the traditional
  moon.jpg, moon_normals.png and moon_horizon.png in the main texture directory.

- the ZL0 texture covers -180 to 180 deg longitude and 90 to -90 deg lattitude. 
  I.e. the entire moon, same as the traditional renderer.

- All higher zoomlevel tiles cover -80 to +80 longitude and 70 to -70 latitude,
  i.e. the center of the near side. Polar areas, extreme E/W limb and far side 
  will be rendered with the ZL0 texture only.

- tiles provided may be sparse. Missing tiles will be rendered with the corresponding
   part of the next available lower ZL tile. This supports providing very high 
  resolution tiles for very limited areas, only.

- extension for alb texture can be any of jpg, webp, png, searched for in that order. 
  Normal and Horizon textures can have png or webp extension, but only the lossless
  compressed flavours make any sense.

- textures can have arbitrary size, i.e. not power-of-2, not square.
  This supports reducing resolution to account for the perspective of tiles
  away from the center of the moon.

- albedo textures must be entirely shading and shadow free to support realistic 
  shading and self-shadowing via optional normal and horizon textures. Providing 
  only a albedo texture (with baked in fixed shading) is supported. 
  But normal and horizon textures will not be loaded without albedo present.
