# Coordinates in pschitt!


## Projection on the ground

- Projection of the ellipse barycenter

$(x, y) = f(g_x, g_y)$

$$ x = (g_x * sin(az) - g_y * cos(az) * sin(alt)) * focal + tel_X - (tel_Z) * cot(alt) * cos(az) $$
$$ y = (g_x * cos(az) + g_y * sin(az) * sin(alt)) * focal + tel_Y - (tel_Z) * cot(alt) * sin(az) $$

