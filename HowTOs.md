# Getting code hotswap working

## Update 9/20/22
 - Using JDK 8 like below no longer works for me.
 - I was able to get it working using JDK 17 using the instructions here - http://hotswapagent.org/mydoc_quickstart-jdk17.html

## (Any IDE)

 - Download the jdk for java 8 update 181 if you don't already have it (and install it): https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html
 - Download DCEVM for java 8 update 181: https://github.com/dcevm/dcevm/releases/tag/light-jdk8u181%2B2
 - Download the latest hotswap-agent-`<version>`.jar: https://github.com/HotswapProjects/HotswapAgent/releases/latest
 - Run `DCEVM-8u181-installer-build2.jar` as Administrator.
   - If the JDK directory isn't in the list automatically, locate it using `Add Installation Directory...`
   - Select java installation directory for jdk 1.8.0-181 press “Install DCEVM as altjvm” button.

## Eclipse

 - Go to Window-Preferences.
 - Click on Java->Installed JREs. Click Add and find the 1.8.0-181 jdk that you patched with DCEVM earlier.
 - Expand Installed JREs and click on Execution Environments. Click JavaSE-1.8, and select the DCEVM-patched jdk.
 - Add these to the VM arguments in your Desktop run configuration: `-XXaltjvm=dcevm -javaagent:c:\<path-to-hotswap-agent>\hotswap-agent-1.4.1.jar`
 - After the project has had a chance to build, execute the desktop run configuration in debug mode.

## References
 - http://hotswapagent.org/mydoc_quickstart.html
 - http://hotswapagent.org/mydoc_setup_eclipse.html
 - http://hotswapagent.org/mydoc_quickstart-jdk17.html