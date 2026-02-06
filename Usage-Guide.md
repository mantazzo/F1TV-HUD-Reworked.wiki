Using the overlays is actually pretty simple as well. The following will assume that you have already done the [Installation Guide](Installation-Guide) and you have already done the initial setup. By now you should be familiar with how the Terminal system works (at least a little).

# Step 1: Launching the system  
Open the Terminal window in the main folder of the project, and enter the following command: `node index.js` (or `npm start`).  
<img width="518" height="120" alt="Node server start" src="https://github.com/user-attachments/assets/f9727304-8ec3-44dd-9813-b5b0630bc8db" />

This will launch the system, sometimes you may need to wait a little.  
You should receive a message asking for port. Enter the port you will use and press Enter. By default, it will use the default game port (20777) if you don't enter anything. The port entered should match the redirection port (if you use redirection by SimHub, for example) or the in-game set port (if this Overlay system is the only thing you will use).  
<img width="709" height="126" alt="Entering port number" src="https://github.com/user-attachments/assets/55d5f551-9c0e-4c8d-92ed-d40fa81526be" />

And that's it, if there's no port conflict (as in, port is already used by another app, for example), the system will be running and the overlays will be operational!  
<img width="777" height="223" alt="System running" src="https://github.com/user-attachments/assets/04bf6e40-345f-434d-9b7b-97c641036eff" />

All that's left to do is to use the overlays.  
# Step 2: Using the overlays  
When the server is running, you can use various overlays to add to recordings or streams - all available overlays are just website links. Check the [AVAILABLE_OVERLAYS.md](https://github.com/mantazzo/F1TV-HUD-Reworked/blob/main/AVAILABLE_OVERLAYS.md) file to see what overlays are available, what are the links and what sizes you should use (or aim for).  
I will not cover how to add the links as sources - there are various guides for various tools.  
The terminal window will cover all opened or closed pages, as well as changes done in the General Config.  
<img width="509" height="213" alt="System working" src="https://github.com/user-attachments/assets/9581872c-b8e3-4a64-9ba0-6887ca3a96a8" />

# Step 3: Stopping the system  
Of course, there will be a time when you want to stop running the system. Stopping it is pretty simple - you can either go to the Controller Extended page and press the big red "Stop Server" button...  
<img width="780" height="215" alt="Stop Server" src="https://github.com/user-attachments/assets/ffcd5a16-af49-4a84-9374-0c9555f31192" />

..or you can just press "Ctrl" and "C" at the same time in the Terminal window to stop the running process. Yes, it is a "Copy" shortcut, and yes, it works like that in the Terminal.  
<img width="398" height="80" alt="Shut Down from Controller" src="https://github.com/user-attachments/assets/2c81ec6b-ce11-4eb2-9801-2b57930d5333" />

The text in the image above is only seen when you stop the system through the Controller page.  
Just closing the Terminal window without initiating the "stop" procedure may leave the server process running until you restart your computer (for example).

---

Have fun using the overlay system! And see, it really isn't that bad to use.