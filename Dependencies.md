## Alternative to dependencies downloading
* Fully aware that people like a fast solution and don't often follow instructions I included the downloaded libs within the project itself. 
* Obviously increasing size but insuring you would have at least a pre solved solution should future methods of obtaining the dependencies no longer work.
* I would check out the project and point the PATHs to these internal files if you are not downloading the libs and altering PATHs for future global use.
### Alternatives 
* Available [Here](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/tree/master/src/jars "Get Alternative Solution") 
#### Java
* Sadly I opted to store Java on my PATH so you will download this separately as explained below.
#### JavaFX
* Downloading JavaFX lib will be the same as re-bundling the files at this link into a `lib` folder
* [Download my JavaFX 13 lib](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/tree/master/src/jars/javafx-sdk-13.0.1/lib "Download JavaFX")
#### Redis (Jedis)
* Downloading the lite .exe files or the lib can be found in the project itself, you will not need to find the `.exe` downloads, I have done so to stop any problems of finding malicious files on the internet.
* [Download the Redis/Jedis lib/Jar](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/jars/jedis-3.2.0.jar "Download Redis")
***
## Notes
![Notes](data:image/png;base64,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)
* The project was developed using the Java JDK Version 13.0.1
* Since Java Version 8, JavaFX and Java Parted ways from a singular dependency. 
* To set up your IDE or system to run the project you must install/download an appropriate level of the Java JDK (minimum 11) (expected 13) and the JavaFX Libary from official sources below.
***
## Java
* JDK is the Java Development Kit
* Java is installed and runs on over 3 Billion devices and is one of the main reasons why the project was developed using this Programming Language
* You don't need to be a full-on Programmer, Software Engineering or a Hacker to utilize Java, almost certainly there is a version of Java installed on your system already, simply the project requires a specific version/level
* [Go to my Java Wiki page](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/wiki/Java "Read my Java Wiki Page")
* [Get Java JDK](http://jdk.java.net/java-se-ri/13 "Download Java JDK 13")
***
## IDE - Java JVM Args Setup
* JVM - Java Virtual Machine
* Rule 1 - Don't be afraid of command-line arguments 
* During the run of the project from and IDE the command line arguments are short and sweet and you will only need to set them once!
### Intellij IDEA IDE Setup
![IntelliJ IDEA](https://s.appbrain.com/static/202003041452037/blob/sdk-logos/intellij_idea.png)

#### 1. After downloading the Java & JavaFX dependencies
`--module-path ${PATH_TO_FX} --add-modules javafx.controls,JavaFX.fxml,JavaFX.graphics --add-reads javafx.graphics=ALL-UNNAMED --add-opens javafx.graphics/com.sun.javafx.perf=ALL-UNNAMED`




***
## JavaFX

***
## Recommendations


***
## Common Problems 


***
 