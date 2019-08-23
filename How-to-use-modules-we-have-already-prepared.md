## CUI

### startup CUI
```bash
# Linux/Unix/Mac OS X
$ exeCUI
# Windows
$ exeCUI.bat
```

### use sub-commands (platform-independent)

```bash
# ls
user@domain dir> ls
directory1 files
# cd
user@domain dir> cd directory1
#
user@domain directory1> ls
pdb1rvb.pdb
# validate pdb file
user@domain directory1> validatePDB pdb1rvb.pdb
```

### guv -> plt file conversion for visualization of solvent distribution function calculated by 3D-RISM

```bash
user@domain CSB> cd sample/guv
user@domain guv> ls
alanineDipeptide_T.pdb alanineDipeptide.guv
user@domain guv> guvplt alanineDipeptide.guv

```



## GUI

### startup GUI

```bash
# Linux/Unix/Mac OS X
$ exeGUI
# Windows
$ exeGUI.bat
```

## PDB/PDBMLViewer

```bash
# Linux/Unix/Mac OS X
$ exeBioPolymerViewer  sample/1rvb/1rvb.xml
# Windows
$ exeBioPolymerViewer.bat  sample\1rvb\1rvb.xml
```


## analysis of trajectory calculated by sander in AmberTools

```bash
$ cd sample/mdcrd
$ ls
trajectoryAnalysis.input alanineDipeptide.mdcrd
$ exeTrajectoryAnalyzer trajectoryAnalysis.input
```



## For trouble shooting

If you have any problems when executing modules above, please check output by them like following.
```
[System info]
1. OS
  Name: Windows 10
  Architecture: amd64
  Version: 10.0
  Data model: 64
2. Java
  Version: 1.8.0_191
  Vendor: Oracle Corporation
  JVM Type: Java HotSpot(TM) 64-Bit Server VM
```