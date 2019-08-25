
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

File contents if output files are followings:  
`traj-analysis-test.angle`
```
     #step       #1@N-1@CA-1@C     #15@O-19@O-34@O
         1           108.56223            51.17098
         2           108.53746            51.16125
         3           108.49004            51.16756
         4           108.49956            51.14681
         .                   .                   .
         .                   .                   .
         .                   .                   .
       997           108.00469            61.60110
       998           108.42865            61.51006
       999           108.92988            61.42949
      1000           109.42517            61.37292
```
,
`traj-analysis-test.distance`
```
     #step           #1@C-1@CB           #1@C-14@O
         1             2.48884            14.84318
         2             2.48998            14.84256
         3             2.49153            14.84370
         4             2.49267            14.84472
         .                   .                   .
         .                   .                   .
         .                   .                   .
       997             2.50955            15.81333
       998             2.51095            15.81327
       999             2.51268            15.81395
      1000             2.51431            15.81391

```
,
`traj-analysis-test.torsion`
```
     #step              #1@O-1@C-2@N-2@H
         1                     178.19011
         2                     178.21407
         3                     178.22132
         4                     178.16836
         .                             . 
         .                             . 
         .                             . 
       997                     178.34249
       998                     178.96984
       999                     179.70296
      1000                    -179.46793
```
