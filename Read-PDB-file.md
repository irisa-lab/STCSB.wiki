Here, we will show you simple example to read PDB file.

- [Project settings](#Project-settings)
- [Add Scala source code](#Add-Scala-source-code)
- [Compile](#Compile)
- [Execute compiled program](#Execute-compiled-program)

## Project settings

We assumes you have followed the guide in [Setup development environment](Setup-development-environment) for SBT settings.

## Add Scala source code

You can get atom coordinates from PDB file by simple code via classes we have already prepared.

Please copy following contents to `src/main/scala/test/MyApp.scala`

```scala
package test

import jp.ac.kyutech.bio.irisalab.csb.pdb.storage.AtomInfo
import jp.ac.kyutech.bio.irisalab.csb.pdb.reader.PDBReader

object MyApp {
  def main( args:Array[String]){

    if( args.length ==0 ){
      println("No pdb file epecified!! Exit!!")
      System.exit(0)
    }

    // Pass pdb file path by first command line argument
    varl pdbFilePath:String = args(0)

    //Read pdb file by PDBReader we have already prepared
    var pr:PDBReader = new PDBReader()
    val atoms:Array[AtomInfo] = pr.startReading( pdbFilePath )

    //Print atoms to standard-outout
    for( atom <- atoms ) {
      println(atom)
    }
  }
}
```

## Compile

1. Move to root directory of CSB
2. Set environmental variable `ST_TARGET` and `ST_ARCH`
```bash
# ST_TARGET = Windows/Linux/MacOSX
# ST_ARCH = 32/64

# bash
export ST_TARGET=Windows
export ST_ARCH=64
# tcsh
set ST_TARGET=Windows
set ST_ARCH=64

#Windows 
set ST_TARGET=Windows
set ST_ARCH=64
``` 
3. execute `sbt assembly`

Finally, you will get `csb-test-assembly-win64.jar` if you sepcified ` ST_TARGET=Windows` and `ST_ARCH=64` in `CSB/jar`

## Execute compiled program

```bash
# 1. Use java command
# Windows 64bit
java -cp jar\csb-test-assembly-win64.jar test.MyApp sample\1rvb\pdb1rvb.pdb
# Linux 64bit
java -cp jar/csb-test-assembly-linux64.jar test.MyApp sample/1rvb/pdb1rvb.pdb
```

Then, you will get atom coordinates information on standard-output.
