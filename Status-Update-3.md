Continuing to set up Development Environment to run Project CodeNet/WALA on Windows w/ Windows Powershell:

I ran this command within the Powershell to run the docker image and then get it onto VNC Viewer:

docker run -v C:/Users/GWC2018/Desktop/RCOS:/input -v C:/Users/GWC2018/Desktop/RCOSoutput:/output -p 5901:5901 -t julianwindows/wala:walacodenetdev 

After that command, I went onto VNC Viewer, and connected the image to localhost:1

In the dev environment: open a terminal and run the analysis command:
java -cp /home/wala/AnalysisCodeGenerator/target/AnalysisGraphGenerator-0.0.1-SNAPSHOT.jar -DoutputDir=/output -DSDG=true com.ibm.wala.codeNet.WalaToGNNFiles /input/<one of the test files>


If this runs correctly:
install software in the walacodenetdev instance and run the docker commit on your machine.