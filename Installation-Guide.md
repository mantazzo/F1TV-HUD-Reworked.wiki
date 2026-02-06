The overall setup of these overlays isn't really that difficult, even if it looks that way. You just need to set up Node.js server on your computer and install the required packages. This tutorial will assume that you have already downloaded the Github release of the Overlays. This part also assumes you're setting this up on Windows OS.

# Step 1: Installing Node.js

While there is an official installation option, I would recommend using "version managers" - they will automate stuff for you, so you just need to select which version to run.  
The two most well-known "managers" are called [Nodist](https://github.com/nodists/nodist) and [NVM](https://github.com/coreybutler/nvm-windows).  
This Wiki will also cover how to install both of them and set them up. **Use either one, do not use them both.**  
You can also just use the official installation, if you know what you're doing.

## Step 1a: Installing Nodist and setting up

1. Download the installer and run it.  
The installer can be found [here](https://github.com/nodists/nodist/releases/latest). At the moment, the latest version of the installer is 0.10.3.
2. Run the installer and install the Nodist manager.  
To make sure you don't run into issues, I suggest not installing it in the "Program Files" folder - choose a simple location instead.  
The installation should go pretty smoothly, so just finish when you install it.  
<img width="497" height="386" alt="Nodist Installation Window" src="https://github.com/user-attachments/assets/ba251fee-0781-4c9e-bb26-244c0b27a041" />  

3. Run Windows Terminal and check if Nodist was installed correctly.  
You can just right-click with your mouse on the Start button and you should see an option for Windows Terminal (or Windows Powershell, or even Command Line, depending on Windows version). Open it, then in the newly opened Terminal window, type `nodist` to check whether it was installed.  
If you see something like the image below, congrats, you have installed it correctly!  
<img width="387" height="164" alt="Nodist Terminal Check" src="https://github.com/user-attachments/assets/07b492f9-a8d0-4e08-8211-3ac2a63dce38" />  

4. OPTIONAL: Set a newer version of Node to use.  
That one is pretty simple - just enter `nodist global <version>`, where <version> is the version number. Currently, the latest LTS (Long-Term Support) version is 24.13, so you can enter `nodist global 24.13` and press Enter. This will use version 24.13 of Node.js Runtime globally.  
By default, Nodist comes with version 20.10.0, which should be enough for this project, so this step is optional - but running a newer version is also a good thing. Additionally, this project is tested with the latest LTS version.
<img width="524" height="204" alt="Nodist Terminal Setup" src="https://github.com/user-attachments/assets/914d2a02-67a5-4170-b5b6-311a7573c8cb" />

And our setup with Nodist is done! You can check whether the Node.js Runtime works with entering `node -v` command into the Terminal - if it is working correctly, you will see the version installed.  
Bonus - if you want to save a few MB of space, and you installed a newer version of the Runtime, you can run `nodist - 20.10` to remove the version Nodist came with.  
<img width="331" height="257" alt="Nodist Terminal Test and Removal" src="https://github.com/user-attachments/assets/be02c2ce-b40e-43dd-9644-27a0384d4fbb" />

## Step 1b: Installing NVM and setting up

1. Download the installer.  
The installer can be found [here](https://github.com/coreybutler/nvm-windows/releases/latest), and the current latest version is 1.2.2 at the time of writing. Make sure that you are downloading the ACTUAL setup.  
<img width="413" height="310" alt="NVM Setup file" src="https://github.com/user-attachments/assets/e2dd4323-45d9-4680-b925-7d7dab1d2b21" />

2. Install NVM.  
Nothing much to note here, since most of the setup here is only for those who know what they are doing, but you can change the installation folder if you wish. You can skip entering the email address here if you're not interested in Node.js news (you most likely won't be).  
<img width="497" height="387" alt="NVM install window" src="https://github.com/user-attachments/assets/e8557233-2df8-4715-a328-95311104556b" />

After installation, Powershell window will open, you can either keep working in it, or close it and use Terminal, your choice.  
3. Install Node.js and set up the version.  
In the Terminal or Powershell window, enter this: `nvm install lts`. This will install the latest LTS version (24.13.0 at the moment). You can also enter the specific version instead of the "lts" part (for example, `nvm install 24.13.0`).  
<img width="468" height="245" alt="NVM Node install" src="https://github.com/user-attachments/assets/1d3c3e96-f40d-432c-9d3b-50fc6dafcb9e" />

After the installation is complete, enter the command written to make sure Node.js is active. In this example, the command is `nvm use 24.13.0`. Note that this will require administrator privileges.  
<img width="337" height="125" alt="NVM Node use" src="https://github.com/user-attachments/assets/5e86c84c-0142-498a-89c7-f3ddcdc5d056" />

After you enter that, `npm` and `node` commands will start working. You can check the versions using `node -v` and `npm -v`, both commands will give you a correct answer.  
<img width="366" height="222" alt="NVM testing npm and node commands" src="https://github.com/user-attachments/assets/cb83d2a2-6687-453f-8b2d-e7784b5e2e4a" />

That's it, our setup with NVM is done and you're ready to set up the overlays system!

# Step 2: Initial Overlays system setup

After setting up the Node.js Runtime, time to set up the Overlays system. It's pretty straightforward.

1. Open Terminal and navigate to the main folder of the project.  
You can do that in multiple ways - either manually using console commands, or right-clicking your mouse on the empty space in the folder while holding the Shift button - you should be able to see an option to open Terminal.  
In any case, you should see something like this:  
<img width="481" height="154" alt="Project start window" src="https://github.com/user-attachments/assets/96d46c38-e2f6-42a2-878d-bb5ae1026a51" />

2. Do the initial setup.  
In the Terminal window, enter `npm install`. This will download and set up required modules.  
<img width="507" height="350" alt="Project installing modules" src="https://github.com/user-attachments/assets/e8bc6e5d-ffc7-4194-b264-54ad1319bcf1" />

You will see a new folder as well, called "node_modules". This is a required folder, and this is basically the "heart" of our project.

---

That's it, our project is [ready to be used](Usage-Guide)! See, I told you - the setup only *looks* difficult, when in fact it really isn't.  
However, I may explore other options to simplify it even more, if possible.