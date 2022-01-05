You can use XivAlexander to specify a very specific FPS values. Use **Configure > Lock Framerate** to access this window.

**You will probably want to disable in-game FPS limiter from System Configuration.**

Screencap below is what happens if you open this window while not having this feature active. It will log GCD drifts regardless.
![20220103172804122](https://user-images.githubusercontent.com/3614868/147962610-3f70e5d4-dee9-42f0-a57d-4b6424c678d6.png)

## Automatic Mode
Tick **Automatic**, and enter values to **Target Framerate Range** and **Render Interval Deviation**.

XivAlexander will look for the best fps value within the range you've specified that will minimize gcd drifting. Try out different values for **Render Interval Deviation** to reduce the chances of your GCDs lapsing to next frame.

## Manual Mode
In conjunction to above, specify **Global Cooldown** value that you want to optimize framerate for, and then click on **Adjust Framerate to Minimize Cooldown Clipping** to calculate the best value.

Otherwise, you can manually enter values into **Render Interval** or **Framerate**. You can check the current values from the main control window.

## Examples
### Jobs with static GCDs
Best use case for using **Automatic**.

![20220103174301604](https://user-images.githubusercontent.com/3614868/147962515-18054e16-ab24-4041-a812-3fe8bbb70728.png)

### Jobs with dynamic GCDs
![20220103174019248](https://user-images.githubusercontent.com/3614868/147962448-d5a6243f-f7bf-41b0-b03b-5f755b60d915.png)

#### Recommendation
You may want to stick to `Synchronize Processing to Cooldowns and Animation Locks` instead.
![20220103173513960](https://user-images.githubusercontent.com/3614868/147962413-938840ce-fa96-4697-b510-5065cdc80dcf.png)
