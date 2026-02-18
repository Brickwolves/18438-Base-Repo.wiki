# Classes
Classes are where you put your code in Java.

## Creating a Class
To create a class, simply right click on the folder you want to put your class in, then select "New" > "Java Class." Then type a name that describes what you will put in the class.

Lets start by creating a class that spins a motor. Create a new class in your "TeleOp" folder and call it "NewOpMode". It should look like this.

<img width="1920" height="700" alt="image" src="https://github.com/user-attachments/assets/5ed83f5a-f67f-41cd-8229-eea49a511d72" />

An "OpMode" is a type of class where you directly control the robot, and a "TeleOp" is a type of OpMode where the robot can be controlled with driver input. 

To finish turning this class into a TeleOp, type "@TeleOp" at right above the "public class NewOpMode" line. Then, after the word "NewOpMode," type "extends BaseOpMode". Note that you may have to hover over it and select "import class"

Now your code should look like this. The "import" lines will appear automatically.

<img width="1189" height="437" alt="image" src="https://github.com/user-attachments/assets/8214342f-0d4f-403e-ac54-944c8a4099bc" />

Now, you'll notice that your line of code is going to throw an error. To deal with this, you'll need to create two "methods" in the class, called "externalInit" and "externalLoop"

<img width="530" height="291" alt="image" src="https://github.com/user-attachments/assets/3fcb1789-a61d-4178-b423-adfe5d5947a3" />

Usually, methods are blocks of code that will only run when you "call" them. However, these two methods are special. The init method runs once when you initialize the opmode, and the second one LOOPS when your robot is running. These are the ONLY methods that operate like this in your codebase.
### Making the Motor

Setting up a motor requires three lines of code. First is the motor object. An object is an instance of one class within another class, so in this case, we are creating an instance of our "Motor" class inside our TeleOp class. To do this, type "Motor," followed by whatever you want to call the motor. Hover over the word "Motor" and click import class. When it prompts you for which "Motor" you want to import, select the one from firstInspires.ftc.teamcode.

<img width="502" height="415" alt="image" src="https://github.com/user-attachments/assets/f1d36e7e-3d91-4f86-ae11-d613db777ba3" />

Now we need to initialize the motor. In your externalInit method, type this line of code, which tells the code where the motor is plugged into in the control hub and tells it to use the default settings.

<img width="449" height="104" alt="image" src="https://github.com/user-attachments/assets/59f5ccea-5f2c-4380-a6b0-6e1cd940c03a" />

Finally, in the loop, set the power of the motor, like this:

<img width="291" height="106" alt="image" src="https://github.com/user-attachments/assets/e0089a11-791d-4e17-9d7a-c8b57a53caba" />

### File Structure

When Making a large code base, we use a clear class hierarchy, like this:

<img width="511" height="261" alt="FileStructure drawio" src="https://github.com/user-attachments/assets/aaf36028-f8bc-4069-bd30-70ab90175208" />

So every part of your code gets accessed from your "subsystems." These are your intakes, depositors, drivetrains, etc. These can be defined pretty arbitrarily, but each subsystem 


