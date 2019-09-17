## Build tool

We recommend [Simple build tool (SBT)](https://www.scala-sbt.org/), open-source build tool for Java/Scala which similar to Java's Maven and Ant, especially version 1.2.3 since we have developed STCSB by SBT 1.2.3.

If you use SBT, You do not have to install Scala by yourself. SBT will handle it.

Please refer [SBT official documents](https://www.scala-sbt.org/1.x/docs/Setup.html) to know how to install SBT.

## Setting up project

We explain how to set-up project for SBT using STCSB.


### Clone the repository

Firstly, please clone the repository

```bash
git clone https://github.com/irisa-lab/STCSB.git
```

You can see directocy structure of STCSB is as follows:
```
CSB
├── bin
├── conf
├── jar
├── README.md
└── sample
```

### Add files

Secondly, please add files for SBT project.

Please add 
- directories `src/main/scala` and `project` 
- Scala source code in `src/main/scala`
- plugin setting file for SBT as `project/plugins.sbt` 
```sbt
//https://github.com/sbt/sbt-assembly/tree/v0.14.7
addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "0.14.7")
```
- project setting file for SBT as `build.sbt`
```sbt
import sbtassembly.AssemblyPlugin.autoImport._

name := "csb-test"
organization := "test"
scalaVersion := "2.12.6" //Specifiy which version of Scala used in the project. We recommend 2.12.6

//Root directory
lazy val rootDir = baseDirectory in ThisProject


val os = sys.env.get("ST_TARGET").getOrElse("Linux")
val arch = sys.env.get("ST_ARCH").getOrElse("64")

val STCSBJar:String = os match{
  case "Linux"  =>    s"csb-assembly-linux${arch}.jar"
  case "Windows" =>   s"csb-assembly-win${arch}.jar"
  case "MacOSX" =>   "csb-assembly-macosx-cocoa-64.jar"
  case _  =>          s"csb-assembly-linux${arch}.jar"
}

unmanagedJars in (Compile)  += Attributed.blank(file( rootDir.value + STCSBJar ))


//-----------------------------------------
// assembly
//-----------------------------------------

// Configure main class in packaging
mainClass in assembly := Some("test.MyApp")

val assemblyJar:String = os match{
  case "Linux"  =>   s"$name-assembly-linux${arch}.jar"
  case "Windows" =>  s"$name-assembly-windows${arch}.jar"
  case "MacOSX" =>      "$name-assembly-macosx.jar"
  case _  =>         s"$name-assembly-linux${arch}.jar"
}

assemblyOutputPath in assembly := rootDir.value / ".." / "jar" / assemblyJar
```


So, finally, directory structures are like following:
```
CSB
├── bin
├── build.sbt
├── conf
├── jar
├── project
│   └── plugins.sbt
├── README.md
├── sample
└── src
    └── main
        └── scala
```