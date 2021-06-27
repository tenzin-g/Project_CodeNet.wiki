Welcome to the Project_CodeNet wiki!

Setting up the Development Environment to run analysis on CodeNet via Windows machine:

This is the command I ran on the Windows Powershell- this command should start the docker image and get it ready to view on VNC Viewer
 docker run -v C/Users/GWC2018/Desktop/RCOS:/input -v C/Users/GWC2018/Desktop/RCOS:/output -p 5901:5901 -t julianwindows/wala:walacodenetdev

After running this command on my device, I am getting the desired output on Powershell however, the image is not being connected to VNC Viewer so I can't run analysis. 