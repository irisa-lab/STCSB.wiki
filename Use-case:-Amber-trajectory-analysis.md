
## Analysis of trajectory calculated by sander/pmemd in Amber

```bash
$ cd sample/amber
$ ls
5residues.mdcrd.zip  5residues.prmtop  5residues.rst  trajectoryAnalysis.input
```

`trajectoryAnalysis.input` contents:
```bash
prmtop 5residues.prmtop # file name for parameter and topology
mdcrd 5residues.mdcrd # file name for trajectory
prefix traj-analysis-test # file prefix for output files

distance 1@C-1@CB #calculate distance between C of residue 1 and CB of residue 1
distance 1@C-14@O

angle 1@N-1@CA-1@C #calculate angle among N, CA, and C of residue 1
angle 15@O-19@O-34@O

torsion 1@O-1@C-2@N-2@H #calculate torsion angle among O, C of residue 1 and N, H of residue 2
```

```bash
# unzip archive to extract trajectory
$ unzip 5residues.mdcrd.zip
$ ls
5residues.mdcrd 5residues.mdcrd.zip  5residues.prmtop  5residues.rst  trajectoryAnalysis.input

# execute sample 
$ exeTrajectoryAnalyzer trajectoryAnalysis.input
$ ls
5residues.mdcrd 5residues.mdcrd.zip  5residues.prmtop  5residues.rst
traj-analysis-test.angle  traj-analysis-test.distance  traj-analysis-test.torsion
trajectoryAnalysis.input
```
