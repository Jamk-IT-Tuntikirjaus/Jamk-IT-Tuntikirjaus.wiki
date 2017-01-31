# Setting up development environment

## 1.0 Setup VirtualBox

### 1.1 Download Linux distribution

The development environment is Ubuntu, so if you don't have Ubuntu, please download VirtualBox from Oracle.
* Download Ubuntu mate 16.04.1 desktop.

### 1.1 Create VirtualBox

Name VirtualBox project     
Type: Linux     
Version: Linux 64-bit   
Memory size: 4096 MB

Create virtual hard disk image now  
Disk Type: VDI (VirtualBox Disk Image)   
Storage type: Fixed size    
Select folder for Image     
Size: 16 GB

### 1.2 Setup VirtualBox

#### Settings - System

Display
Processors: 4   
Monitors: 2 (If you use)

Storage     
Select Controller IDE   
Change controller ide to the previously downloaded Ubuntu (.iso file).  
You can do this by clicking the disk image under the disk image (right side).    


>    Memo   
When setting up the virtual computer, select Linux and Ubuntu 64 bit.  
You can specify the ram, in this case, 4gigs should be fine.  
Create a virtual hard drive.  
Select D:\ as the folder if you are working in Labranet.  
16gb, VDI and Fixed size.
After this, go to the setting and select general - advanced and change the snapshot folder to D: also.  
System - Processor -> 4 CPU.  
Display - Screen -> Video memory 128mb, monitor count 2 if you want to.  
Storage ->  


### 1.3 First run for VirtualBox

Boot up the virtual machine.    
Install Ubuntu Mate.    
Install with updates.   
Select the option of wiping the data and installing.    
Ubuntu asks you to remove disk after installation, which VirtualBox will remove automatically after notification and restarts Ubuntu.   

### 1.4 Installing base programs

Login to Ubuntu     
Open terminal   
>   
Installing Atom text editor   
>>   
sudo add-apt-repository ppa:webupd8team/atom    
sudo apt update     
sudo apt install atom
>
Installing new node that we use
>>  
sudo apt install curl   
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -   
sudo apt-get install -y nodejs  
>  
After this, using npm version command, you will see the version numbers. Look at node and if the version number looks  
If it was correct, continue.  
>>   
npm version     
>   
Go to github and fork angular2 project repository.  
Copy fork path  
>>  
git clone http://github-repository-path/  
>   
Change your folder to where angular2 project is located and run the following commands:  
>>  
sudo npm install --global  
sudo npm install  
sudo npm run server

Now you can access http://localhost:3000/ in any browser.  

    NOTE.   If server command gives you an error or you cannot access localhost,
            you might have to fork the repository again.

If you can see the page, congratulations, everything is working.    

#### Atom settings

Open atom and there choose file and search for the angular2 folder. From here you can change the look of the page.

    NOTE.   If you want, you can install the following packages to atom to keep
            text clean in look:  

            atom-typescript
            markdown-writer
            atom-beautify

After this, copy the repository from wiki, if you want to change it locally.  
Open a new terminal window or close the server with **ctrl + c** command (keypair).  

If you are still in the angular2 folder, go to root using command cd ..  
>   
In root     
>>  
git clone "link to the wiki repository"     

##### Window screen size adjust

If you want to make the Ubuntu Mate window bigger in the vm window, inside Mate go to System - Preferences - Hardware - Display and change the screen size to match your screen.  

##### Bootstrap to project

>   
Adding bootstrap inside the angular2 folder using command:  
>>   
npm install ng2-bootstrap --save  

Insert the bootstrap material link to the header of src/app/index.html:  

    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet">

##### @angular/materials to project
>   
Install ng2 material with command:
>>   
npm install @angular/material  

Insert these two links to the header of index.html:  

    <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">  
    <link href="https://unpkg.com/@angular/material/core/theming/prebuilt/indigo-pink.css" rel="stylesheet">  

##### Hammerjs to project

Install hammerjs with:
>   npm install hammerjs --save  

Make sure the hammerjs file is imported in app/polyfills.browser.ts, if not add this line:

    import 'hammerjs';

If you want to use the gesture emulator in desktop browser, add this to index.html head:

    <>script src="http://cdn.rawgit.com/hammerjs/touchemulator/master/touch-emulator.js"><>/script>  
    <>script>  
      TouchEmulator();  
    <>/script>
>
Go to app/app.module.ts and add these lines:  

    import { HammerGestureConfig, HAMMER_GESTURE_CONFIG } from '@angular/platform-browser';  
        export class MyHammerConfig extends HammerGestureConfig  {  
            overrides = <any>{  
                'swipe': {velocity: 0.4, threshold: 20} // override default settings  
            }  
     }

And into

    @Ng2Module{  
    providers: [ ...,  
    {  
          provide: HAMMER_GESTURE_CONFIG,  
          useClass: MyHammerConfig  
    }  
    ... ]  
    }  

>    
npm install moment  

    Add this line to the typescript file where you want to use momentjs:  
    import * as moment from 'moment';  
  
  
## Docker  
0. Go to the folder where the project is using cd
1. If you haven't built an image yet, go ahead and do it by running sudo docker build -t desiredtagname .  
The -t stands for tag and is meant to make the image more readable. The . tells docker to look for a docker file  
in the same folder as you are in.  
2. When the image has finished building you should see the image on the list by running sudo docker images.  
3. Then you can run the image with sudo docker run -p 3000:3000 desiredtagname  
-p stands for port and you can specify the port and you can specify the to and from eg. change 2000:3000 and the   website would be found in localhost:2000. The port after the : specifies the port inside the docker container.  
