## Set Environment variable, ST_HOME

- Linux/Unix
```bash
# Assuming /home/user/CSB is a root directory
# bash
export ST_HOME=/home/user/CSB
# csh, tcsh
set ST_HOME=/home/user/CSB
```
- Mac OS X
```bash
# Assuming /home/user/CSB is a root directory
export ST_HOME=/home/user/CSB
```
- Windows
```bat
rem Assuming c:\home\user\CSB is a root directory
set ST_HOME=c:\home\user\CSB
rem -------------------------------------------
rem If path to a root directory contains white-spaces,
rem enclose a path by double-quotes
set ST_HOME="C:\Program Files\CSB"
```



## Setting Environment variable, PATH


- Linux/Unix
```bash
# bash
export PATH=$PATH:$ST_HOME/bin
# csh, tcsh
set PATH=$PATH:$ST_HOME/bin
```
- Mac OS X
```bash
export PATH=$PATH:$ST_HOME/bin
```
- Windows
```bat
set PATH=%PATH%:%ST_HOME%\bin
```