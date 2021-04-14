## Snake

The implemented Snake environment is the classic Snake game as it is known. For every food the snake eats, it grows one square larger and when the snake hits either the wall or itself, it dies. The snake can move in any direction, up, right, down, left, but if the opposite action of the last action is predicted, then the last action continues since a 180° turn is an invalid move.

![Snake Env](images/snake.png)

#### GUI Configurations:

* **Grid Size**: Sets the size of the environment.
* **Snake Vision**: Sets how much of the environment the snake sees, more information below.

#### State Representation:  

The data that the environment exposes and which the RL agent receives is composed of two parts.

The first part is the position of the food in the form of two float values between 0 and 1, which indicate how far the food is from the head of the snake for each axis. For example, the food position [0.9, -0.1] would indicate that the food is far right from the snake's head and slightly above the snake's head. And the food position [-0.1, 0.9] would indicate that the food is slightly left from the snake's head and far below the snake's head.

The second part is a binary representation of the state of the cells surrounding the head of the snake in a one-dimensional array. If a cell is either a wall or part of the snake, the state of the cell is 1 and if not, the state is 0. How many cells are included around the head of the snake, or in other words how far the snake can see, can be configured in the GUI with the Snake Vision parameter.

#### Rewards by the environment:

* Snake eats a piece of food: **+ 10**
* Snake moves: **- 0.1**
* Snake dies: **- 1**
* Snake reaches maximum length: **+ 100**

These rewards have been shown to work relatively well in tests. The purpose of the small penalty at each movement is to encourage the snake to go directly to the food with as few movements as possible without detours.

## Breakout

The implemented Breakout environment is the classic Breakout game as it is known. The paddle at the bottom can be moved left and right and the goal is to hit as many blocks as possible at the top while keeping the ball in play and preventing it from falling down.

![Breakout Env](images/breakout.png)

#### GUI Configurations:

* **Paddle Size**: Sets the size of the paddle.

#### State Representation:

The data that the environment exposes and which the RL agent receives is composed of two parts.

The first part is the position of the paddle in the environment in the form of two values between 0 and 1, indicating the x-axis position of the left end of the paddle and the x-axis position of the right end of the paddle.

The second part is the position of the ball in the environment in the form of two values, again between 0 and 1, indicating the x-axis position of the ball and the y-axis position of the ball.

#### Rewards by the environment:

* Ball hits a block at the top: **+ 1**
* Ball falls down (Game Over): **- 10**


## Pong

![Pong Env](images/pong.png)