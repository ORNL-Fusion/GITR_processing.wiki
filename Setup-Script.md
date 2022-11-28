A python script is used to create the .nc files needed to run GITR. The following is the template script. 

```ruby 
import sys, os
sys.path.insert(0, os.path.abspath('../../../python/'))

import shutil
import solps
import make_geom_<example>
import make_ParticleSource_<example>

r,z, rW,zW, rCoarse, zCoarse, addedPoints = make_geom_<example>.<example_name>(gitr_geometry_filename='gitrGeometry.cfg', \
                                    solps_geomfile = 'assets/<solps_geomfile>.ogr', \
                                    solps_targfile = 'assets/b2fgmtry', \
                                    solps_rz = 'assets/solps_rz.txt', \
                                    gitr_rz = 'assets/gitr_rz.txt', \
                                    surf_coarse = 'assets/surf_coarse.txt', \
                                    surf_ind = 'assets/surf_ind.txt', \
                                    numAddedPoints = 100, \
                                    surface_Z = 74)

os.remove('gitrGeometry.cfg0')
shutil.move('gitrGeometry.cfg', '../input/gitrGeometry.cfg')

solps.readEquilibrium(filename = 'assets/<B_feild>.eq', \
                                    solps_geom = 'assets/b2fgmtry', \
                                    solps_mesh_extra = None, \
                                    plot_variables = 0, \
                                    r_wall = r, z_wall = z)

shutil.move('bField.nc', '../input/bField.nc')

solps.process_solps_output_for_gitr(dakota_filename = 'assets/dakota', \
                                   nR = 500, nZ = 1000, plot_variables = 0, \
                                   b2fstate_filename = 'assets/b2fstate', \
                                   r_wall = r, z_wall = z)

shutil.move('profiles.nc', '../input/profiles.nc')

'''
make_ParticleSource_<example>.point_source(nP = int(2e2))
'''

make_ParticleSource_<example>.simple2D(nP = int(1e4), \
                                    geom = '../input/gitrGeometry.cfg', \
                                    targFile = 'assets/rightTargOutput', \
                                    wallFile = 'assets/gitr_rz.txt', \
                                    coordsFile = 'right_target_coordinates.txt', \
                                    surf_coarse = 'assets/surf_coarse.txt', \
                                    surf_ind = 'assets/surf_ind.txt', \
                                    profilesFile = '../input/profiles.nc', \
                                    ftDFile = 'assets/ftridynBackgroundD.nc', \
                                    ftCFile = 'assets/ftridynBackgroundC.nc', \
                                    configuration = 'random', \
                                    plot_variables = 1, \
                                    r_W=rW, z_W=zW, rCoarse=rCoarse, zCoarse=zCoarse, addedPoints=addedPoints)

shutil.move('particleSource.nc', '../input/particleSource.nc')
```

***
A `dakota` file is needed to process solps outputs for GITR. The setup script must first be run without creating `dakota` and failed. Then, the following code can be put in a text editor and saved as a `.sh` file in the `assets` folder. The `rmin`, `rmax`, `numr`, `zmin`, `zmax`, and `numz` must be changed to fit your example. 

```ruby
~/solps-iter-data/build/xsolps-iter-data -task=get_gitr -rmin=1.0 -rmax=2.4 -numr=500 -zmin=-1.4 -zmax=1.4 -numz=1000 -solps_geometry=assets/b2fgmtry -solps_state=assets/b2fstate -left_target=assets/rightTargOutput -right_target=assets/leftTargOutput -result=assets/result -dakota_result=assets/dakota
```

***
The function `solps.readEquilibrium` is used to create the magnetic field with the `b2fstate` file and a `<B_feild>.eq` file.

![GITR Instruction Guide](https://user-images.githubusercontent.com/111808752/204368214-25be3929-c5dc-4f0b-b552-6248560512de.png)

***
The `solps.process_solps_output_for_gitr` functions imports the following plasma parameters that can be used by GITR.

![GITR Instruction Guide (2)](https://user-images.githubusercontent.com/111808752/204371338-070c1d3e-c2f4-42a8-ae25-691eb9cc6bc6.png)


