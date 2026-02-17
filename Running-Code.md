# Running Your Code
Now, the fun part. To run your code, get your driver station out and connect it to the robot wifi (like we did when we configured the robot). Wait a few seconds for the robot to connect, then select the opmode that you coded (it'll have the same name as the class unless you changed it to be called something else). Press INIT, and then press the play button, and your code should work!

## What if it doesn't work
There are a few errors you might see when you do this:

### Null Pointer Exception
This means you forgot to initialize something. Below the error messages are the lines where the error was triggered. You only need to worry about the first indented line. Scroll all the way to the right and see that it will say the class that the error came from and the line that it came from. Go to that line in your code, and notice what objects you are using in that line. So if the line is where you told it to move the motor, then the motor is the object you are using. Then go up to ExternalInit, and you'll notice that you haven't initialized that motor. Initialize the object like this (or the equivalent for whatever object you're using) and reupload code

<img width="387" height="45" alt="image" src="https://github.com/user-attachments/assets/4e11ed9c-9644-4980-b51b-6397228952da" />


### Illegal Argument Exception
If you get an illegal argument exception, it means that the name you gave something in your code does not match up with any of the names in your config. Make sure you spelled everything right (remember it is case sensitive and spaces matter), and that you have the right config activated.

