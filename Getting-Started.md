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
* [Download the Redis/Jedis lib/Jar](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/jars/jedis-3.2.0.jar?raw=true "Download Redis")
***
## Notes
![Notes](https://n6s6b6w9.stackpathcdn.com/client/w_100,q_lossy,ret_wait/https://lh3.googleusercontent.com/GeOzu79DxYvDYBJoL0jf-u2mHH6VYwqeb8IPoHunxJuuVtD208U0ri5KEc2BYXwbGe89=w100)
* The project was developed using the Java JDK Version 13.0.1
* Since Java Version 8, JavaFX and Java Parted ways from a singular dependency. 
* To set up your IDE or system to run the project you must install/download an appropriate level of the Java JDK (minimum 11) (expected 13) and the JavaFX Libary from official sources below.
***
## Redis (Jedis)
![Redis](https://static.javatpoint.com/redis/images/redis-tutorial.png)
* A small KEY VALUE store that uses cache memory.
* Redis Server launches before the Application runs with `host:localhost`
* In the project Redis is used to record clicked on nodes and temporarily store requested changes to the Graph.
* [Download the Redis/Jedis lib/Jar](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/jars/jedis-3.2.0.jar?raw=true "Download Redis")
***
## Java
![Java](https://logoeps.com/wp-content/uploads/2013/03/java-eps-vector-logo-200x200.png)
* JDK is the Java Development Kit
* Java is installed and runs on over 3 Billion devices and is one of the main reasons why the project was developed using this Programming Language
* You don't need to be a full-on Programmer, Software Engineering or a Hacker to utilize Java, almost certainly there is a version of Java installed on your system already, simply the project requires a specific version/level
* [Get Java JDK: Method 1](http://jdk.java.net/java-se-ri/13 "Download Java JDK 13")
* [Get Java JDK: Method 2](https://openjfx.io/openjfx-docs/#install-java "Follow instructions from Open JavaFX JDK")
***
## JavaFX
![Java](https://www.javatpoint.com/javafx/images/javafx-tutorial.png)
* JavaFX was turned into an external dependency when Java 8 Rolled out and must be included separately.
* JavaFX is a module/lib that contains Classes used to develop and visualize Objects to the user using fxml.
#### FXML
* XML-based user interface markup language created by Oracle Corporation for defining the user interface of a JavaFX application.
* [Download my JavaFX 13 lib](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/tree/master/src/jars/javafx-sdk-13.0.1/lib "Download JavaFX")
* [Open JavaFX](https://openjfx.io/ "Learn about Open JavaFX")
***
## Intellij IDEA IDE Setup
![IntelliJ IDEA](https://s.appbrain.com/static/202003041452037/blob/sdk-logos/intellij_idea.png)
* [Download Jetbrains IntelliJ IDEA ](https://www.jetbrains.com/idea/ "Get IntelliJ IDEA")
### IDE - Java JVM Args Setup
* JVM - Java Virtual Machine
* Rule 1 - Don't be afraid of command-line arguments 
* During the run of the project from and IDE the command line arguments are short and sweet and you will only need to set them once!
#### After downloading the Java & JavaFX dependencies
* Below are instructions on how to set up your IDE to run the App as an IntelliJ Project.
##### 1. Navigate to `File` > `Project Structure` 
* Opening project structure    
![](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/2SETJAVAJDK.png)
##### 2. Underneath the tab `Project Settings` there is an option `Project`
* Viewing project settings
* Now that you have downloaded and installed the `Java JDK 13`
* Set the selected Project SDK to the JDK you have just set up
* Also the `compiler output directory` can be set, this is where your project builds and `Built Artifacts (JAR)` can be found.    
![](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/1SETJAVAJDK.png)
##### 3. Adding `Jedis` & `JavaFX` dependencies to the Project `libraries`
* Clicking the `+` symbol will open a `File IO System Window` that you will be able to navigate and add the libs to the project from.    
![](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/3SETJAVAJDK.png)
##### 4. Added libs
* When you have added the libs to the project they will appear as displayed in this image, `Click Ok` and `Close the Project Structure Window`.  
![](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/4SETJAVAJDK.png)
##### 5. Edit Configurations
* Towards the top right of your IntelliJ IDEA Window you should see the below image.
* Click `The Down Arrow`.
* Click `Edit Configurations`.
![](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/5SETJAVAJDK.png)
##### 6. Set JRE
* JRE - Java Runtime Environment
* Set the JRE to equal the JDK version that the system picks up or the point to the PATH of the JDK lib you downloaded.
https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/6SETJAVAJDK.png)
##### 7. Set JavaFX ENV PATH Variable
* The best option before execution is to take note of where you have stored your JavaFX lib.
* As mentioned above the lib is stored internally as a fallback as to where you can direct the PATH.
* However, set and environment variable by clicking the `+` button and entering the Key and Value.
* This environment variable is not dependant on the operating system, just set it to where the lib folder can be found.
* Click `OK`.
![](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/7SETJAVAJDK.png)
##### 8. Set VM Options
* JRE & JavaFX libs have been set.
* When you click `run` the following arguments are passed to the JVM as command-line arguments.
* The following arguments **should not be altered**.
* The part containing `${PATH_TO_FX}` is replaced with the ENV Variable value you set in step 7 at run time.
* Click the expansion button.
* Copy & Paste in the following to match the picture below.
```bash    
--module-path ${PATH_TO_FX}    
--add-modules javafx.controls,JavaFX.fxml,JavaFX.graphics    
--add-reads javafx.graphics=ALL-UNNAMED    
--add-opens javafx.graphics/com.sun.javafx.perf=ALL-UNNAMED
```
* When your `VM options` match Click `OK`.
![](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/blob/master/src/images/githubImages/8SETJAVAJDK.png)
***
## App Only / JAR Only
![](http://www.icons101.com/icons/12/iOS_78_style_icons_for_Java_by_ChilliTrav/128/jar.png)
### What is a JAR?
* JAR -Java ARchive 
* A package file format typically used to aggregate many Java class files and associated metadata and resources (text, images, etc.) into one file for distribution.
### Download the JAR
* [Download The App](https://github.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/raw/master/out/artifacts/csc3002_computer_science_project_pk01_jar/csc3002-computer-science-project-pk01.jar)
***
## Run Script
* Running the App as a JAR has been made as simple as a One-Time Setup Script.    
<img src="http://www.free-icons-download.net/images/bat-file-icon-71549.png" width=200, height=200/> 
<img src="https://d2.alternativeto.net/dist/icons/bash_117566.png?width=200&height=200&mode=crop&upscale=false" width=200, height=200/>    

### Download the Script
* Opening the file in the browser, `Right-Click` > `Save As`. 
* [Windows: Download](https://raw.githubusercontent.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/master/src/batchfiles/deployScript.bat)
* [MacOS & Linux: Download](https://raw.githubusercontent.com/conor-mcmullan/Graph-Algorithm-Animation-JavaFX-App/master/src/bashfiles/deployScript.sh)
***
# How to run the JAR
## Required Dependencies (Downloads)
* JavaFX 13.0.1 > 
* Java JDK 13.0.0 >
* Jedis Lib
* JAR 
* Start Script 
-------------------------------------------------------------------
# Step 1: Edit the file 
* Open your downloaded `deployScript`
* Following the comments instructions to set all the required environment variables to the PATHs of your downloaded libs and the JAR
-------------------------------------------------------------------
## Windows
![Windows OS](https://enigma-dev.org/docs/wiki/images/thumb/b/ba/Windows.png/200px-Windows.png)
-------------------------------------------------------------------
### Way 1 (Automated):
## Create a Shortcut with elevated privilledges
* Create a Shortcut to the original `deployScript.bat`    
![step1](https://gitlab2.eeecs.qub.ac.uk/40154229/csc3002-computer-science-project-pk01/raw/master/src/images/shortcut/step1.png)
* `Right-Click` on the shortcut    
![step2](https://gitlab2.eeecs.qub.ac.uk/40154229/csc3002-computer-science-project-pk01/raw/master/src/images/shortcut/step2.png)
* `Properties` > `Shortcut` > `Advanced..`    
![step3](https://gitlab2.eeecs.qub.ac.uk/40154229/csc3002-computer-science-project-pk01/raw/master/src/images/shortcut/step3.png)
* Enable `Run as Administrator`    
![step4](https://gitlab2.eeecs.qub.ac.uk/40154229/csc3002-computer-science-project-pk01/raw/master/src/images/shortcut/step4.png)
-------------------------------------------------------------------
### Way 2 (Manual):
#### Command Prompt:
* Press: Windows Key
* Type: cmd
* Right, Click On "Command Prompt".
* Choose "Run as administrator".
#### Navigation:
* Move to the location of the "deployScript.bat" file.
#### Launch:
* Command to type: `deployScript.bat`
* Press enter to execute.
-------------------------------------------------------------------
## Linux & MacOs
![Linux](https://d1yjjnpx0p53s8.cloudfront.net/styles/logo-thumbnail/s3/0023/4014/brand.gif?itok=M_d2kGqH)
![MacOs](https://logodix.com/logo/70754.png)
-------------------------------------------------------------------
### Terminal:
* Open a new terminal window
### Navigation:
* Move to the location of the "deployScript.sh" file.
### Launch:
* Command to type: `./deployScript.sh`
* Press enter to execute.
-------------------------------------------------------------------
## Common Problems 
### Command Permissions
#### MacOS & Linux  
* You may wish to run as root if you face permission errors, prefixing commands using `sudo [command]`, alternatively you change to `root` level using `sudo su`, using `root` level may prompt you for your admin/user password.
#### Windows Permissions
* Setting Environment variables using `setx -m [key] [value]`, the `-m` or `/M` will possibly cause problems as the script requires a higher level of permissions, although the script may be ran using Administrator it will not work, you must launch the `CMD: Command Prompt` or `PS: Powershell` using `Run as Admin` to elevate permissions.
*** 