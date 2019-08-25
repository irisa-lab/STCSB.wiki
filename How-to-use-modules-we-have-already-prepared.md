
- [CUI](#CUI)
- [GUI](#GUI)
- [PDB/PDBMLViewer](#PDBMLViewer)
- [For trouble shooting](#For-trouble-shooting)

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


## GUI

### startup GUI

```bash
# Linux/Unix/Mac OS X
$ exeGUI
# Windows
$ exeGUI.bat
```

Then, you can see GUI like followings:

- Mac OS X
![GUI for Mac OS X](https://github.com/irisa-lab/CSB/blob/images/csb-gui-macosx-trimmed.png)
- Windows
![GUI for Mac OS X](https://github.com/irisa-lab/CSB/blob/images/csb-gui-windows.jpg)



## PDBMLViewer

```bash
# Linux/Unix/Mac OS X
$ exeBioPolymerViewer  sample/1rvb/1rvb.xml
# Windows
$ exeBioPolymerViewer.bat  sample\1rvb\1rvb.xml

# also PDB file is supported
$ exeBioPolymerViewer  sample/1rvb/pdb1rvb.pdb
# Windows
$ exeBioPolymerViewer.bat  sample\1rvb\pdb1rvb.pdb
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