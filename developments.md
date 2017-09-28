# Developements to be done

- particles emitting in a cone  
the shower/particles should be visible only if the telescope is in the Cherenkov cone  
   - compute this cone for each particle (energy dependant)  
   - determine if the telescope is in the cone (is_particle_visible)

- transmission coefficient in the air for each particle as a function of the distance to the telescope.  
   - first step: boolean, particle visible if transmission coefficient above a limit

- use units from astropy

- profile and speed up camera projection