## Scala code

You can Get atom information in PDB file by simple code via classes we have already prepared.

`src/main/scala/test/MyApp.scala`

```scala
package test

import jp.ac.kyutech.bio.irisalab.csb.pdb.storage.AtomInfo
import jp.ac.kyutech.bio.irisalab.csb.pdb.reader.PDBReader

object MyApp {
  def main( args:Array[String]){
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