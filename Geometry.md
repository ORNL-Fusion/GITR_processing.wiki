To use a particular 2-D geometry in GITR, it must be processed into a `.cfg` file. This involves having the points in the correct order, superimposing the divertor geometry over the device geometry, increasing the fineness, defining the inside of the device, converting the points to line segments, and defining the materials of the device and divertor. Most of this work can be done inside the user made `make_geom_<file_name>.py`. 
***
![Make Geometry Python Guide (6)](https://user-images.githubusercontent.com/111808752/202806549-947d8aeb-688e-4137-a3a0-b488a23aed20.jpg)

The points provided should be assumed to not be in order. Plot them using a language (MATLAB, Python, etc.) and order them chronologically. Typically, these points are located with the coordinates r and z, or `(r,z)`.

***
![Make Geometry Python Guide (7)](https://user-images.githubusercontent.com/111808752/202806571-f6343050-26fa-478d-abdc-17c7b9a9e627.jpg)

The geometry for the target may be contained separately in b2fgmtry or a similar file. This must be superimposed over the device geometry and stitched together using `make_geom_<file_name>.py`.

```ruby
   #get target geometry from b2fgmtry (SOLPS) and stitch to wall geometry
    r_right_target, z_right_target, r_left_target, z_left_target = solps.get_target_coordinates(solps_b2fgmtry_targfile)

    # Replace wall points with b2fgmtry target points
    r_final_coarse, z_final_coarse = gitr.replace_line_segment(r_left_target, z_left_target, r_wall, z_wall)
    r_final_coarse, z_final_coarse = gitr.replace_line_segment(r_right_target, z_right_target, r_wall, z_wall)
```
***
![Make Geometry Python Guide (8)](https://user-images.githubusercontent.com/111808752/202806597-38114e12-380c-47a9-ac7a-276e557117ff.jpg)

Depending on the fineness of the geometry, the number of points may have to be increased in the divertor area to achieve better statistics in erosion results. `numAddedPoints` is user-defined. `W_indicesCoarse` is an array of the target (tungsten) while it is coarse. The target will be redefined later as well.

```ruby
    # Increase Fineness of W Divertor Surface
    W_indicesCoarse = np.array(range(30,45))
    
    #set number of added points in a line segment to be proportional to the length of the segment
    rSurfCoarse = r_final[W_indicesCoarse]
    zSurfCoarse = z_final[W_indicesCoarse]
    dist = np.sqrt((rSurfCoarse[:-1]-rSurfCoarse[1:])**2 + (zSurfCoarse[:-1]-zSurfCoarse[1:])**2)
    totalDist = np.sum(dist)
    addedPoints = numAddedPoints*dist/totalDist
    print('addedPoints',addedPoints)
    for i,v in enumerate(addedPoints): addedPoints[i] = round(v)
    addedPoints = np.array(addedPoints,dtype='int')
    
    #populate rSurfFine and zSurfFine with the added points
    rSurfFine = rSurfCoarse[0]
    zSurfFine = zSurfCoarse[0]
    for i,v in enumerate(addedPoints):
        rBegin = rSurfCoarse[i]
        zBegin = zSurfCoarse[i]
        rEnd = rSurfCoarse[i+1]
        zEnd = zSurfCoarse[i+1]
        dr = (rEnd-rBegin)/(v+1)
        dz = (zEnd-zBegin)/(v+1)
        for j in range(1,v+1):
            rSurfFine = np.append(rSurfFine,rSurfCoarse[i]+j*dr)
            zSurfFine = np.append(zSurfFine,zSurfCoarse[i]+j*dz)
        
        rSurfFine = np.append(rSurfFine,rSurfCoarse[i+1])
        zSurfFine = np.append(zSurfFine,zSurfCoarse[i+1])
    
    r_final, z_final = gitr.replace_line_segment(rSurfFine, zSurfFine, r_final, z_final)
    W_indices = np.array(range(W_indicesCoarse[0], W_indicesCoarse[-1]+numAddedPoints))
```
***
![Make Geometry Python Guide (9)](https://user-images.githubusercontent.com/111808752/202806614-eb0166c3-6e75-4f4e-bb9a-18c2f567064b.jpg)

Using a function in `make_geom_<file_name>.py`, the inward direction of each line segment must be defined. This will most likely have to be set manually. The following code will show the original direction of each line segment and inDir indices are modified to switch the direction of any line segment not pointing inward. These inDir indices are specific to this example where 0 starts at the top left corner.

```ruby
    #define interior side of each line segment in the geometry with inDir
    inDir = np.ones(len(r_final))
    inDir[0:20] = inDir[22] = inDir[26:30]  = -1

    #populate lines and check that vectors point inward
    #edit lines above so that interior is correctly defined
    lines = gitr.gitr_lines_from_points(r_final, z_final)
    gitr.lines_to_vectors(lines, inDir, 'inDir', plt)
```
***
![Make Geometry Python Guide (10)](https://user-images.githubusercontent.com/111808752/202806711-af419a30-6105-4b2d-bbda-44e5ecc09371.jpg)

The points are connected as line segments to create a whole geometry.
***
![Make Geometry Python Guide (11)](https://user-images.githubusercontent.com/111808752/202806722-b0b156ea-d3c1-454a-9e70-2540585cacd5.jpg)

Define the material of the target area. These line segments will be the only interactive surfaces recognized by the simulation. They will be capable of reflection and sputtering. The remainder of the wall will not be interactive, and particles that strike those line segments will simply be absorbed and re-sampled. 

```ruby
    #define the divertor target segments, targ_indices, a material and an interactive surface
    Z = np.zeros(len(r_final))
    surfaces = np.zeros(len(r_final))
    Z[W_indices] = 74;
    surfaces[W_indices] = 1;
```
***
Once the geometry is complete, convert it into a `.cfg` file using `make_geom_<file_name>.py`. 

```ruby
    #populate geometry input file to GITR
    gitr.lines_to_gitr_geometry(gitr_geometry_filename+'0', lines, Z, surfaces, inDir)
    gitr.removeQuotes(gitr_geometry_filename+'0', gitr_geometry_filename)
```