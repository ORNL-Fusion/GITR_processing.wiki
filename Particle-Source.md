A particle source can be created in the `setup.cfg` file or with an outside code that can write a `particleSource.nc` file that the `setup.cfg` can read from. The script that creates the `particleSource.nc` file is also responsible for finding the sputtered flux and impurity flux of whatever surface and plasma are being analyzed. 

# Methods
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
# Flux and Energy 
To determine the yields of sputtering, the particle properties and the surface material must be defined. This starts by defining the interaction material's indices out of the whole geometry. This could be the indices where the divertor is or wherever particle interactions take place.

Next, the interaction surface must have the angle between its line segments and the major radius defined. This can be done using this script. the angles are measured in radians. 
```ruby
R = R[interaction_indices]
Z = Z[interaction_indices]

r1 = R[:-1]
r2 = R[1:]
z1 = Z[:-1]
z2 = Z[1:]

slope = np.zeros(len(r1))
Alpha = np.zeros(len(r1))
for i in range(len(r1)):
    if (r2[i]-r1[i])!=0:
        slope[i] = (z2[i]-z1[i])/(r2[i]-r1[i])
        Alpha[i] = np.abs(np.arctan((z2[i]-z1[i]) / (r2[i]-r1[i])))
    elif (r2[i]-r1[i])==0:
        slope[i] = 100
        Alpha[i] = 89.999*np.pi/180

Alpha = np.abs(Alpha) 
Beta = np.abs(np.pi/2 - Alpha)
```
These angles will be used to determine the ion energy-angular distributions (IEADs) and the location distributions for surface atoms. 

***
The following code can be used to estimate the energy and angle of a particle as it reaches a surface. This code uses a repository to determine the electron and ion temperature at each index of the interacted surface which is referred to as `profile`. The ion charge can be changed to simulate different types of particles. This code also includes `FittingParameters_NonW` which is a function that estimates the angle of approach for @@@@@@@@@

```ruby
def FittingParameters_NonW(E):
    Eth=45.3362
    Esp = np.ones(len(E))
    f = np.zeros(len(E))
    b = np.zeros(len(E))
    c = np.zeros(len(E))
    ThetaMax = np.zeros(len(E))
    for i,v in enumerate(E):
        if v<Eth:
            continue
        elif v>=Eth and v<49:
            f[i],b[i],c[i] = 2.9557, 5.8879, 0.9465
        elif v>=49 and v<51:
            f[i],b[i],c[i] = 1.7735, 4.3144, 0.9468
        elif v>=51 and v<53.5:
            f[i],b[i],c[i] = 1.2707, 3.6458, 0.8840
        elif v>=53.5 and v<57.5:
            f[i],b[i],c[i] = 1.1002, 3.3751, 0.9604
        elif v>=57.5 and v<65:
            f[i],b[i],c[i] = 0.4622, 2.5095, 1.0118
        elif v>=65 and v<75:
            f[i],b[i],c[i] = 0.4622, 2.5095, 1.0118
        elif v>=75 and v<85:
            f[i],b[i],c[i] = 2.7960, 3.4029, 0.8841
        elif v>=85 and v<95:
            f[i],b[i],c[i] = 2.1152, 2.6541, 0.9226
        elif v>=95 and v<110:
            f[i],b[i],c[i] = 1.7312, 2.1735, 0.9489
        elif v>=110 and v<130:
            f[i],b[i],c[i] = 1.6230, 1.6737, 1.0004
        elif v>=130 and v<170:
            f[i],b[i],c[i] = 1.7195, 1.5092, 1.0176
            ThetaMax[i] = 30.54
        elif v>=170 and v<250:
            f[i],b[i],c[i] = 2.0138, 1.3460, 1.0316
            ThetaMax[i] = 51.98
        elif v>=250 and v<400:
            f[i],b[i],c[i] = 2.2531, 1.2151, 1.0310
            ThetaMax[i] = 59.47
        elif v>=400 and v<750:
            f[i],b[i],c[i] = 2.4324, 1.1313, 1.0171
            ThetaMax[i] = 62.20
        elif v>=750 and v<2000:
            f[i],b[i],c[i] = 2.4383, 0.9940, 0.9936
            ThetaMax[i] = 66.00
        else:
            print('WARNING: TABULAR SPUTTERING FITTING PARAMETERS MISSING')
    return Esp, f, b, c, ThetaMax

def get_incoming_IEADs(q, profiles, surfW, rmrsCoarse, rmrsFine):
    #extract plasma parameters at the wall indices
    teCoarse = profiles['te_target'][surfW]
    tiCoarse = profiles['ti_target'][surfW]
    
    #get temp as a function of rmrsCoarse
    fte = scii.interp1d(rmrsCoarse, teCoarse, fill_value='extrapolate')
    fti = scii.interp1d(rmrsCoarse, tiCoarse, fill_value='extrapolate')
    
    #interpolate temp at points in rmrsFine
    te = fte(rmrsFine)
    ti = fti(rmrsFine)

    SimpleEnergyEst = 2*ti+3*te*q

    if q<0:
        Esp, f, b, c, ThetaMax = FittingParameters_NonW(SimpleEnergyEst)
        AngleEst = ThetaMax
    else: AngleEst = 70*np.ones(len(SimpleEnergyEst))

    return SimpleEnergyEst, AngleEst


energyI, angleI = get_incoming_IEADs(<Ion Charge>, profiles, surfW_left, rmrsCoarse, rmrsFine)
```

