- mkdir SimpleSparkProject
- Create a .sbt file in SimpleSparkProject/build.sbt
- Create a file SimpleSparkProject/src/main/scala/SimpleApp.scala  (mkdir -p /src/main/scala/)
- Then go to SimpleSparkProject directory.
- sbt package
- sbt run OR
- scp /Users/bentano/Static/tool_bidata_opt/workspace/SimpleSparkProject/target/scala-2.10/simple-project_2.10-1.0.jar thomas@memory:
- /opt/spark-1.6.1-bin-hadoop2.6/bin/spark-submit --class SimpleApp --jars /opt/spark-1.6.1-bin-hadoop2.6/lib/spark-streaming-kafka-assembly_2.10-1.6.1.jar simple-project_2.10-1.0.jar

-- simple.sbt -- 
name :="Simple Project"
version:= "1.0"
scalaVersion :="2.10.3"
libraryDependencies += "org.apache.spark" % "spark-core_2.10" % "1.6.1" % 
libraryDependencies += "org.apache.spark" % "spark-streaming-kafka_2.10" % "1.6.1"
// http://mvnrepository.com/artifact/org.apache.spark/spark-streaming_2.10
libraryDependencies += "org.apache.spark" % "spark-streaming_2.10" % "1.6.1"
// http://mvnrepository.com/artifact/org.apache.spark/spark-sql_2.10
libraryDependencies += "org.apache.spark" % "spark-sql_2.10" % "1.6.1"

-- 
a ajouter dans /project/plugins.sbt: 
addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "0.14.3")  and OR addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "4.0.0")

--
in terminal sbt package or sbt assembly ( fat jar) 
-- 
in intellij ide possible to run the class
--
https://github.com/davidB/scala-archetype-simple : generer modele de structure pour maven pour scala intellij
https://github.com/typesafehub/sbteclipse
https://github.com/mbonaci/spark-archetype-scala pour generer modele pour maven pour scala eclipse