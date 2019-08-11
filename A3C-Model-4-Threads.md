# 4 Threads A3C
![](https://github.com/Caffa/Breakout-v4-deterministic/blob/master/Breakout%20Gifs/4FramesPerformance.gif)
Here is a gif of the trained model running.
## Training
The "Results/Important Results/Run with 4 Threads - Best Model" folder contains the results for training the 4 Threads A3C Model with the parameters as shown below

![4 Thread Model Parameters](https://github.com/Caffa/Breakout-v4-deterministic/blob/master/Parameters/4%20Thread%20Model.png)

## Testing
The "Results/Important Results/Deployment (Evaluate All Trained Weights)" contains the code and results for testing the 16 Threads A3C Model to find which trained weights were the best.

We then ran the top 7 best trained weights for a 100 episodes each. The code and results of that are in "Results/Important Results/BenchMark/4 Thread" along with the end state images for each episode.