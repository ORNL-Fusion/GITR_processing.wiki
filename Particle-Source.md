A particle source can be created in the `setup.cfg` file or with an outside code that can write a `particleSource.nc` file that the `setup.cfg` can read from. 

## `.cfg` method
This method requires adding a section to the `impurityParticleSource` section of the `setup.cfg` file. 
The initial conditions for the particles is included under `impurityParticleSource.initialConditions` as shown in the following block.

```
impurityParticleSource = 
{
    nP = <number of particles>;
    sourceStrength = <source strength>;
    Z = <Z value>;
    source_material_Z = <Z value of surface>;
    source_material_SurfaceBindingEnergy = <Binding energy of surface>;

	initialConditions = 
	{
		x_start = <x starting location in meters>;
		y_start = <y starting location>;
		z_start = <z starting location>;
		energy_eV_x_start = <x starting energy in eV>;
		energy_eV_y_start = <y starting energy>;
		energy_eV_z_start = <z starting energy>;
		impurity_amu = <atomic mass of impurity>;
		impurity_Z = <Z value of impurity>;
	        charge = <charge in e>;
                energy_eV = <initial energy>;
                phi = <initial phi angle in degrees>;
                theta = <initial theta angle in degrees>;
    };
    ionization = {remains the same};
    recombination = {reamains the same};
};
```
This method is good for testing a system quickly.

## `.nc` method

When using a `particleSource.nc` file to store the information for a particle source, it must be filled in using Python. The following is a simple point source code that will yield the same results as using the `setup.cfg` method. 

```ruby
def point_source(nP):
    x = <x starting location in meters>*np.ones(nP)
    y = <y starting location>*np.ones(nP)
    z = <z starting location>*np.ones(nP)
    vx = <x starting velocity in m/s>*np.ones(nP)
    vy = <y starting velocity>*np.ones(nP)
    vz = <z starting velocity>*np.ones(nP)

    #########################################
    #make NetCDF Particle Source file
    #########################################

    rootgrp = netCDF4.Dataset("particleSource.nc", "w", format="NETCDF4")
    npp = rootgrp.createDimension("nP", nP)
    xxx = rootgrp.createVariable("x","f8",("nP"))
    yyy = rootgrp.createVariable("y","f8",("nP"))
    zzz = rootgrp.createVariable("z","f8",("nP"))
    vxx = rootgrp.createVariable("vx","f8",("nP"))
    vyy = rootgrp.createVariable("vy","f8",("nP"))
    vzz = rootgrp.createVariable("vz","f8",("nP"))
    xxx[:] = x
    yyy[:] = y
    zzz[:] = z
    vxx[:] = vx
    vyy[:] = vy
    vzz[:] = vz
    rootgrp.close()
```
The `particleSource.nc` can be implemented in the `setup.cfg` by adding the following block. The inclusion of `method = 1` ensures the 
 `particleSource.nc` file is used.
```
particleSource =
{
    ncFileString = "particleSource.nc";
};
impurityParticleSource =
{   method=1;
    nP = <number of particles>;
    sourceStrength = <source strength>;
    Z = <Z value>;
    source_material_Z = <Z value of surface>;
	initialConditions = 
	{
		impurity_amu = <atomic mass of impurity>;
		impurity_Z = <Z value of impurity>;
	        charge = <charge in e>;
                energy_eV = <initial energy>;
                phi = <initial phi angle in degrees>;
                theta = <initial theta angle in degrees>;
    };
    ionization = {remains the same};
    recombination = {reamains the same};
};
```

