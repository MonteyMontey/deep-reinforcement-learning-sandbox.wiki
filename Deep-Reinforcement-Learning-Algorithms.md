## Double Dueling Deep Q-Learning Network (DDDQN)

(short description)

#### Configurations:
* **Learning Rate** - The learning rate of the neural network.
* **Gamma** - Determines how much future rewards are valued. When Gamma is closer to zero, the agent tends to consider only immediate rewards. When Gamma is closer to one, the agent will consider future rewards with greater weight.
* **Batch Size** - The number of training samples for one forward pass through the network during training.
* **Tau** - Specifies the rate at which the target network is updated, or in other words, how much of the target network is replaced by the prediction network at each step. 
* **Layer 1 Neurons** - The number of neurons in the first dense layer of the network.
* **Layer 2 Neurons** - The number of neurons in the second dense layer of the network.

## Deep Deterministic Policy Gradient (DDPG)

(short description)

#### Configurations:
* **Learning Rate (Alpha)**
* **Learning Rate (Beta)**
* **Gamma**
* **Batch Size**
* **Tau**
* **Layer 1 Neurons**
* **Layer 2 Neurons**

## Soft Actor-Critic (SAC)

(short description)

#### Configurations:
* **Learning Rate (Alpha)**
* **Learning Rate (Beta)**
* **Gamma**
* **Batch Size**
* **Tau**
* **Reward Scale**
* **Layer 1 Neurons**
* **Layer 2 Neurons**