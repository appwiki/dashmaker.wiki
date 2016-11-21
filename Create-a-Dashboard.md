After you have played around with lots of other dashboards and gauges in DashMaker, you probably want to get started and make your own, right?!

Well making a dashboard is super easy, just follow along with these steps and you should have it done in no time.

Gauges are the building blocks for dashboards and can be used to display any metric, e.g. speed, revs, fuel, etc.. The finished gauge we are designing should look like [this](https://s3.amazonaws.com/carfrenzy/gauges/Hk6183Ege_large.jpg).

1) Download the following file to your phone.

<img src='https://s3.amazonaws.com/carfrenzy/wiki/gauge_background.png' width='200'>

2) Launch DashMaker and hit the Gauges tab, then the + button at the bottom to Create New Gauge.

3) Click the Edit icon to start editing the gauge

4) First of all, enter the basic info for your effect as follows : 
- **Gauge Name**: Silver Gauge
- **Tags**: silver,gauge (anything you like here)

5) Click on the blue plus icon to add your first layer -> select Add Image -> navigate to the round background you have just downloaded in step 1

6) You should now have a background for your gauge!

7) Now time to add some numbers round the side. Click the + icon again -> this time select Add Dial

8) You now have a number ring which automatically scales to the metric you are using, e.g. 0-8 represents 0-8000 rpm for RPM {pid_revs}, but if you changed the metric to speed {pid_speed}, it would rescale to 0-140 automatically!

9) Now we need a needle to point to the correct number - download the following file and add this as a new image layer as you did in step 5.
<img src='https://s3.amazonaws.com/carfrenzy/wiki/gauge_needle.png' width='200'>

10) In order to get the correct rotation for the needle, we use the rotation property and the tag {tag_pct} which varies from 0.0 (min) to 1.0 (max) - enter this as your rotation formula

11) Scroll down again to Text Effects -> Outline -> select color to Black. Hit the tick both times.

12) Repeat steps 7 - 11 to add the Meme text at the bottom 'BUT WHEN I DO, I DON'T'

13) Your effect is finished! Hit the back button at the top left of the screen and then you can share with the world when you are ready by using the 'Upload Effect' action!

14) That's it! Have fun! And lets see what you come up with!
