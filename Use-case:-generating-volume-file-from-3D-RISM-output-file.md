
## Use-case: generating volume file (.plt) from 3D-RISM output file


### Go to `sample/3drism` directory

Please go to `3drism` directory in `sample` directory.

```bash
$ cd sample/3drism
```

Then, you can see guv file, file for solute–solvent distribution function calculated by 3D-RISM.

```bash
$ ls
alanineDipeptide_T.pdb alanineDipeptide_water.guv
```

### startup CUI

```bash
# Linux/Unix/Mac OS X
$ exeCUI
# Windows
$ exeCUI.bat
```

### Execute `guvplt` sub-command

Please execute `guvplt` sub-command to get plt file.
You can use command/argument completion.

```bash
user@domain 3drism> guvplt alanineDipeptide_water.guv
```

Then, you will get .plt files for distribution function of oxygen and hydrogen of water.

```bash
user@domain 3drism> ls
alanineDipeptide_T.pdb alanineDipeptide_water.guv
alanineDipeptide_water-0.plt alanineDipeptide_water-0.txt 
alanineDipeptide_water-1.plt alanineDipeptide_water-1.txt 
```
You can remove `alanineDipeptide_water-*.txt`, transient-files.

In the case of this sample input file,
- alanineDipeptide_water-0.plt: distribution function of oxygen of water.
- alanineDipeptide_water-1.plt: distribution function of hydrogen of water.

You can open these plt files by molecular graphics systems such as VMD, UCSF Chimera, and PyMol.