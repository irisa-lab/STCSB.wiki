
## Analysis of trajectory calculated by sander/pmemd in Amber

```bash
$ cd sample/amber
$ ls
5residues.mdcrd.zip  5residues.prmtop  5residues.rst  trajectoryAnalysis.input
```

`trajectoryAnalysis.input` contents:
```
prmtop 5residues.prmtop
mdcrd 5residues.mdcrd
prefix test
distance 1@C-1@CB
distance 1@C-14@O
angle 1@N-1@CA-1@C
angle 15@O-19@O-34@O

torsion 1@O-1@C-2@N-2@H
```

```bash
# unzip archive to extract trajectory
$ unzip 5residues.mdcrd.zip
$ ls
5residues.mdcrd 5residues.mdcrd.zip  5residues.prmtop  5residues.rst  trajectoryAnalysis.input

# execute sample 
$ exeTrajectoryAnalyzer trajectoryAnalysis.input
$ ls
5residues.mdcrd 5residues.mdcrd.zip  5residues.prmtop  5residues.rst  test.angle  test.distance  test.torsion  trajectoryAnalysis.input
```
