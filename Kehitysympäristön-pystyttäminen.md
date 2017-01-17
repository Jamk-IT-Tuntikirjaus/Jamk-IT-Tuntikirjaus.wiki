The development environment is Ubuntu, so if you don't have Ubuntu, please download VirtualBox from Oracle.  
Download Ubuntu mate 16.04.1 desktop.  
When setting up the virtual computer, select Linux and Ubuntu 64 bit.  
You can specify the ram, in this case, 4gigs should be fine.  
Create a virtual hard drive.  
Select D:\ as the folder if you are working in Labranet.  
16gb, VDI and Fixed size.
After this, go to the setting and select general - advanced and change the snapshot folder to D: also.  
System - Processor -> 4 CPU.  
Display - Screen -> Video memory 128mb, monitor count 2 if you want to.  
Storage -> Change controller ide to the previously downloaded Ubuntu .iso. You can do this by clicking the disk image  
under the disk image (right side).  
Boot up the virtual machine.  
Install Ubuntu Mate.  
Install updates.  
Select the option of wiping the data and installing.  
When you are able to log into Ubuntu, open the terminal.  
Write sudo add-apt-repository ppa:webupd8team/atom, sudo apt update and sudo apt install atom.  
After that, sudo apt install curl.  
Then, curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -   
Then, sudo apt-get install -y nodejs  
After this, using npm version command, you will see the version numbers. Look at node and if the version number looks  
correct, continue.  
Go to github and fork angular2.  
Then in the terminal, git clone "repository path here".  
Change your folder to where angular2 is located and run the following commands:  
sudo npm install --global  
sudo npm install  
sudo npm run server  
Now you can access localhost:3000 in any browser.  
NOTE. If server command gives you an error or you cannot access localhost, you might have to fork the repository again.  
If you can see the page, congratulations, everything is working.  
Open atom and there choose file and search for the angular2 folder. From here you can change the look of the page.  
If you want, you can install the following packages to atom:  
atom-typescript  
markdown-writer  
  
After this, copy the repository from tuntikirjaus wiki, if you want to change it locally.  
Open a new terminal window or close the server with ctrl+c command.  
If you are still in the angular2 folder, go to root using command cd ..  
In root, git clone "link to the wiki repository".  
If you want to make the Ubuntu Mate window bigger in the vm window, inside Mate go to System - Preferences - Hardware -  
Display and change the screen size to match your screen.  
  
Adding bootstrap inside the angular2 folder using command: npm install ng2-bootstrap --save  
Insert the bootstrap material link to the header of src/app/index.html:  
<link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet">  
