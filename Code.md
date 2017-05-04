When coding this project we had to start by getting the raw data from the accelerometer and figuring out which direction we would be using to prevent the cup from spilling. To do this we start by initializing all of the inputs and outputs for the servo, the accelerometer, and the LEDs. Then in order to determine the degree of the servo based on the degree the cup needed to be we made cases for every degree that the cup had range of like this:

        case -39:
        case -38:
            myservo.write(60);
            break;
        case -37:
        case -36:
            myservo.write(61);
            break;
        case -35:
        case -34:
            myservo.write(62);
            break;
        case -33:
        case -32:
            myservo.write(63);
            break;
        case -31:
        case -30:
            myservo.write(64);
            break;

From there these case statements were placed in a function that would later be called in the loop of the program in order to continuously run the function. Next a function was created to get the information from the accelerometer in order to be continuously be ran in the loop. This function is relatively short compared to the last:

      void convert(){
        mma.read();
        mma.getEvent(&event);
        accel=event.acceleration.y*10;
      }

Then we had to create a swtich case statement that would control the LED's that tell the user if the acceleration is reaching an unsafe level.

    switch(accel/10){
        case 0:
          digitalWrite(led1,LOW);
          digitalWrite(led2,LOW);
          digitalWrite(led3,LOW);
          digitalWrite(led4,LOW);
          break;
        case 1:
          digitalWrite(led1,HIGH);
          digitalWrite(led2,LOW);
          digitalWrite(led3,LOW);
          digitalWrite(led4,LOW);
          break;
        case 2:
          digitalWrite(led1,HIGH);
          digitalWrite(led2,HIGH);
          digitalWrite(led3,LOW);
          digitalWrite(led4,LOW);
          break;
        case 3:
          digitalWrite(led1,HIGH);
          digitalWrite(led2,HIGH);
          digitalWrite(led3,HIGH);
          digitalWrite(led4,LOW);
          break;
       default:
          digitalWrite(led1,HIGH);
          digitalWrite(led2,HIGH);
          digitalWrite(led3,HIGH);
          digitalWrite(led4,HIGH);
          break;
      }

Finally all that was left to do was call the functions in the main loop in the following order in order to get the system to run correctly.

    void loop() {
      // Read the 'raw' data in 14-bit counts
      convert();
      react();
    }
  
Now with the coding complete the system is ready to control the cup holder and the LED lights with the accelerometer.