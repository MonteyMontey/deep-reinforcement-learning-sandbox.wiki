## Double Dueling Deep Q-Learning Network (DDDQN)

(short description)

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

(short description)

#### Configurations:
* **Learning Rate (Alpha)** - The learning rate of the actor and target actor network.
* **Learning Rate (Beta)** - The learning rate of the critic and target critic network.
* **Gamma** -  Determines how much future rewards are valued. When Gamma is closer to zero, the agent tends to consider only immediate rewards. When Gamma is closer to one, the agent will consider future rewards with greater weight.
* **Batch Size** - The number of training samples for one forward pass through the network during training.
* **Tau** - Specifies the rate at which the target networks are updated, or in other words, how much of the target networks is replaced by the prediction networks at each step. 
* **Layer 1 Neurons** - The number of neurons in the first dense layer of the network.
* **Layer 2 Neurons** - The number of neurons in the second dense layer of the network.

## Soft Actor-Critic (SAC)

(short description)

#### Configurations:
* **Learning Rate (Alpha)** - The learning rate of the actor and target actor network.
* **Learning Rate (Beta)** - The learning rate of the critic and target critic network.
* **Gamma** -  Determines how much future rewards are valued. When Gamma is closer to zero, the agent tends to consider only immediate rewards. When Gamma is closer to one, the agent will consider future rewards with greater weight.
* **Batch Size** - The number of training samples for one forward pass through the network during training.
* **Tau** - Specifies the rate at which the target networks are updated, or in other words, how much of the target networks is replaced by the prediction networks at each step. 
* **Reward Scale** - Controls the magnitude of the rewards from the environment by scaling.
* **Layer 1 Neurons** - The number of neurons in the first dense layer of the network.
* **Layer 2 Neurons** - The number of neurons in the second dense layer of the network.