# Duncan Larzelere

I study honors mathematics and computer science at the University of Michigan. I build robots in simulation, train them to play games, and put the experiments in your browser.

**Open to part-time work this winter and summer 2027 internships.**

[Portfolio](https://www.dl8ai.com/) · [Résumé](https://www.dl8ai.com/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/duncan-larzelere/)

## How little light does a ping-pong robot need?

My simulated arm sees through two cameras with a 40 ms delay. A CNN finds the ball, a recurrent network estimates its motion, and a policy trained through self-play swings the paddle.

| Full light | 10% light | 3.5% light |
| :---: | :---: | :---: |
| ![Robot camera at full light](https://www.dl8ai.com/see/light_1.jpg) | ![Robot camera at 10% light](https://www.dl8ai.com/see/light_0.1.jpg) | ![Robot camera at 3.5% light](https://www.dl8ai.com/see/light_0.035.jpg) |
| **91%** returned | **89%** returned | **22%** returned |

[Play against the arm](https://www.dl8ai.com/ping-pong) · [Read the experiment](https://slamduncaan747.github.io/pingpong-by-eye/writeup.html) · [Source](https://github.com/slamduncaan747/pingpong-by-eye)

## More experiments

**[BaristaBench](https://www.dl8ai.com/barista-bench) · Robotics and evaluation**  
Can a robot get credit for serving yesterday’s latte? One grader checks the cup and another reconstructs how it was made. A scripted expert completed 29 of 30 payable orders across eight shifts. [How grading works](https://www.dl8ai.com/barista-bench/write-up)

**[Otto](https://www.dl8ai.com/otto) · Game theory**  
A poker agent tracks opponents’ habits with Bayesian updates. It earned more than its fixed baseline against 39 of 40 simulated opponents held out of training. [Source](https://github.com/slamduncaan747/Poker-rl)

**[Melody Diffuser](https://www.dl8ai.com/melody-diffuser) · Generative modeling**  
Draw a curve and a 32M-parameter diffusion transformer turns it into a four-bar melody. [Source](https://github.com/slamduncaan747/Melody-Diffuser)

**[Skiddle](https://www.dl8ai.com/skiddle) · Reinforcement learning**  
Race a PPO skier trained on the game’s own physics. An early version learned to save time by skipping gates. [Source](https://github.com/slamduncaan747/Skidle)
