## Dueling Double Deep Q-Learning Network (DDDQN)

The DDDQN algorithm is an improved version of the original [Deep Q-Learning Network](https://arxiv.org/pdf/1312.5602.pdf), the first-ever implemented deep reinforcement learning algorithm, designed to improve performance. It is the original DQN algorithm with two extensions, [Double Deep Q Learning](https://arxiv.org/abs/1509.06461) and [Dueling Deep Q Learning](https://arxiv.org/abs/1511.06581). 

#### Configurations:
* **Learning Rate** - The learning rate of the neural network.
* **Gamma** - Determines how much future rewards are valued. When Gamma is closer to zero, the agent tends to consider only immediate rewards. When Gamma is closer to one, the agent will consider future rewards with greater weight.
* **Batch Size** - The number of training samples for one forward pass through the network during training.
* **Epsilon Start** - The starting value for Epsilon, which defines the probability with which an action is chosen by complete randomness instead of by the output of the agent's network.
* **Epsilon Decrease** - The amount by which Epsilon is decreased at each step.
* **Epsilon Min** - The lowest value for Epsilon. Once this value is reached, Epsilon will not be decreased any further.
* **Tau** - Specifies the rate at which the target network is updated, or in other words, how much of the target network is replaced by the prediction network at each step. 
* **Layer 1 Neurons** - The number of neurons in the first dense layer of the network.
* **Layer 2 Neurons** - The number of neurons in the second dense layer of the network.

## Deep Deterministic Policy Gradient (DDPG)

Paper: https://arxiv.org/abs/1509.02971

#### Configurations:
* **Learning Rate (Alpha)** - The learning rate of the actor and target actor network.
* **Learning Rate (Beta)** - The learning rate of the critic and target critic network.
* **Gamma** -  Determines how much future rewards are valued. When Gamma is closer to zero, the agent tends to consider only immediate rewards. When Gamma is closer to one, the agent will consider future rewards with greater weight.
* **Batch Size** - The number of training samples for one forward pass through the network during training.
* **Tau** - Specifies the rate at which the target networks are updated, or in other words, how much of the target networks is replaced by the prediction networks at each step. 
* **Layer 1 Neurons** - The number of neurons in the first dense layer of the network.
* **Layer 2 Neurons** - The number of neurons in the second dense layer of the network.

## Soft Actor-Critic (SAC)

Paper: https://arxiv.org/abs/1801.01290

#### Configurations:
* **Learning Rate (Alpha)** - The learning rate of the actor and target actor network.
* **Learning Rate (Beta)** - The learning rate of the critic and target critic network.
* **Gamma** -  Determines how much future rewards are valued. When Gamma is closer to zero, the agent tends to consider only immediate rewards. When Gamma is closer to one, the agent will consider future rewards with greater weight.
* **Batch Size** - The number of training samples for one forward pass through the network during training.
* **Tau** - Specifies the rate at which the target networks are updated, or in other words, how much of the target networks is replaced by the prediction networks at each step. 
* **Reward Scale** - Controls the magnitude of the rewards from the environment by scaling.
* **Layer 1 Neurons** - The number of neurons in the first dense layer of the network.
* **Layer 2 Neurons** - The number of neurons in the second dense layer of the network.