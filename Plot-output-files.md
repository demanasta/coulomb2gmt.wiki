### Plot fault parameters

* `-fproj`: Plot source and receiver faults' trace at surface.

* `-fsurf`: Plot surface of source and receiver faults.

* `-fdep`: Plot intersection of target depth with fault plane.

### Plot stress 

* `-cstress`: Plot Coulomb Stress change.

* `-sstress`: Plot Shear Stress change.

* `-nstress`: Plot Normal Stress change.

* `-fcross`: Plot cross section of stress change or dilatation.

### Plot Strain components

* `-stre**`: Where `**` you can fill all strain components `xx`,`yy`,`zz`, `yz`, `xz`, `xy`.

* `-strdil`: Plot dilatation (Exx + Eyy + Ezz )

>**Overlay Stress/strain on the top of DEM**
>
>`-****+ot`: use `+ot`  after the main argument to overlay the raster output on the top of DEM.
>                  configure transparency in `default-param` file.
>  __Be careful__ transparency can printed only in JPEG, PNG and PDF outputs.

### Plot gps velocities, observed and modeled

* `-dgpsho`: Observed GPS horizontal displacements.

* `-dgpshm`: Modeled horizontal displacements on GPS sites (Okada 1985).

* `-dgpsvo`: Observed GPS vertical desplacements.

* `-dgpsvm`: Modeled vertical displacements on GPS sites (Okada 1985).

> Configure displacement scale in `default-param` file


### Output formats

Default format is `*.ps` file. You can use  the options bellow to convert  to other format and adjust paper size to map size.

* `-outjpg` : Adjust and convert to JPEG.

* `-outpng` : Adjust and convert to PNG (transparent where nothing is plotted).

* `-outeps` : Adjust and convert to EPS.

* `-outpdf` : Adjust and convert to PDF.