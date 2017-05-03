The most important part of the structure is the attachment between the motor and the pivoting cup holder inside because without it properly working the cup will spill. In order to make sure the cup holder equal movement in each direction the structure was made symmetric to avoid any collisions with the moving parts. This required some calculations in order to find the right length of each arm in the connecting rod and the limitations of each joint in the rod.

![](https://github.com/tizzanaj/CupHolder/blob/master/images/motormechanism.jpg)

The first pivot point of the arm is 6.75 cm away from the center pivot of the structure, from there the vertical arm is 12.85 cm long, then finally the horizontal arm is 5.25 cm long starting at the pivot point of the motor. Now the problem we ran into is that the degree of the motor doesn't directly correlate with the degree that the cup would pivot. So in order to calculate the degree needed on the motor to tilt the cup for the corresponding acceleration we have come up with an equation. The ratio between the angle of the cup holder was found by deriving this equation that has an input for acceleration. 

acosd((0.1285.^2-0.0525.^2-(0.132-0.0675.*sind(90-atand(a/9.8))).^2 + (0.022+(0.0675-0.0675.*sind(90-atand(a/9.8)))).^2+0.053.^2)./(-2.*0.0525.*sqrt((0.132-0.0675.*sind(90-atand(a/9.8))).^2 + (0.022+(0.0675-0.0675.*sind(90-atand(a/9.8)))).^2+0.053.^2)))

However this equation became far to difficult to derive as it takes in all the angles and lengths of everything even the values that don't have much effect on the movement of the cup holder. So instead this following equation ignores some of the small specifications in order to get relatively close to the proper angle of the cup holder to keep the water from spilling.

theata = arctan((sin(atan(a./9.8))*0.0675)/0.0525)

Now with this calculation this equation will be able to determine what the angle of the servo should be at.
