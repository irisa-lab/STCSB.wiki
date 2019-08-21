## Build tool

We recommend [SBT](https://www.scala-sbt.org/), especially version 1.2.3 since we have developed CSB by SBT 1.2.3.

## 

### directory structure

```
CSB
├── bin
├── conf
├── jar
├── README.md
└── sample
```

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
name := "csb-test"
organization := "test"
scalaVersion := "2.12.6"


libraryDependencies ++= Seq(
 "org.scala-lang.modules" % "scala-xml_2.12"  % "1.0.6",
 "org.scala-lang.modules" % "scala-parser-combinators_2.12"  % "1.0.7",
)


val os = sys.env.get("ST_TARGET").getOrElse("Linux")
val arch = sys.env.get("ST_ARCH").getOrElse("64")

val swtJar:String = os match{
  //val swtJar:String = sys.env.get("ST_TARGET") match{
  case "Linux"  =>    s"csb-assembly-linux${arch}.jar"
  case "Windows" =>   s"csb-assembly-win${arch}.jar"
  case "Mac" =>   "csb-assembly-macosx-cocoa-64.jar"
  case _  =>          s"csb-assembly-linux${arch}.jar"
}

//-----------------------------------------
// assembly
//-----------------------------------------

// Configure main class in packaging
mainClass in assembly := Some("test.MyApp")

val assemblyJar:String = os match{
//val assemblyJar:String = sys.env.get("ST_TARGET")  match{
  case "Linux"  =>   s"csb-test-assembly-linux${arch}.jar"
  case "Windows" =>  s"csb-test-assembly-windows${arch}.jar"
  case "Mac" =>      "csb-test-assembly-macosx.jar"
  case _  =>         s"csb-test-assembly-linux${arch}.jar"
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
│   └── plugins.sbt
├── README.md
├── sample
└── src
    └── main
        └── scala
```