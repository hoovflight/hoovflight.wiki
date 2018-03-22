Welcome to the Hoovflight wiki!

Here I will help you set up your Hoovflight.

---

**Installation**

Use the hoovflight configurator or any <insertname>flight configurator to install the latest hoovflight firmware found on the release page.

---

**Configuration**

* Hoovflight sets your hoover up as a Tricopter. Motor 1 is your hover motor that is pointed downward. Motors 2 and 3 are on the back and give your forward movement and turning ability. Looking at the back of the hoover, motor 2 will be on the right and motor 3 on the left. If this is not how your motors are set up, then either wire them differently, or use the resource function in the cli tab to remap your motors. 

* You will need to configure your board alignment in the "configuration" tab so that it thinks that any yawing of the hoover is actually a roll (hopefully we will have a video on this soon). We disabled the pitch and yaw PID gains and only left the roll gains which allows us to utilize the tricopter mixer. 

* The way we orient our motor direction is as follows...Looking down from the top of the hoover motor 1 should rotate CW. Looking at the back of the hoover, motor 2 should rotate CCW, and motor 3 CW. 

Besides those settings, you shouldn't have to do anything else out of the ordinary that you wouldn't do for some other quad setup. Set your receiver up on the port and configurator tab, be sure to pop on the OSD and go.  

---

**Modes**

There are three modes you should have on...

* Arm
* Hoov Reverse (sets static motor 1, throttle controls reverse)
* Hoov Flip (right now sets motor 1 reverse and to %100, dangerous)

