## Rendering Options

In the GUI there are three rendering options to choose between: slow rendering, fast rendering and no rendering.
This refers to how long the program pauses between steps and therefore strongly influences the learning speed. If the goal is to train the RL agents as fast as possible, then the "No rendering" checkbox should be checked, as rendering does take a significant amount of time.

## Learning Graph

The learning graph at the bottom right does show the average reward of the last 100 episodes. In this context, an episode means an attempt in the environment until the agent dies.