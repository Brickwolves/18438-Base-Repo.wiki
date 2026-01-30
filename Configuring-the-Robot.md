# 🟩Configuring the Robot
Your config is how your robot knows where each element of the robot is plugged into the control, expansion, or servo hubs. 

## Connecting to the robot. 
Before you configure your robot, you'll need to connect your driver station to it. Turn on your robot and turn on your driver station. To connect to the robot, open the Wifi settings on the driver station. Each control hub has its own WiFi name, by default formatted as FTC-XXXX, or it may have been changed to (Team Number)-RC, as that is required before competitions. When you figure out which Wifi network is your robot, connect to it. By default, the password is set to "password". Then open the driver station app. 

## Configuring
Tap the 3 dots in the top right of the driver station app and select "Configure Robot." Select the "new" button. Then click scan. Click "Control Hub Portal," and "Control Hub," then, since we're configuring a motor, select "Motors."

Find the port that your motor is plugged into (The number is right next to the port). Then go back to the config and click the drop down menu that corresponds with that port (it will start off saying "nothing"). Select the type of motor you're using (Waring Robotics uses exclusively GoBilda 5202/5203/5204). Then select the text box and name your motor. This is case sensitive and must be the same name that you put in your code in quotation marks here:

<img width="415" height="88" alt="image" src="https://github.com/user-attachments/assets/be6eace7-537f-4063-ac73-144e4e16e04d" />

So in this case, we'll call our motor "motor"
