Since it can be a bit tricky, depending on the algorithm and environment, to find good configurations that work well and let the RL agent learn properly, this page documents some configurations that were tested during development and can be copied if needed as a starting point.


***


* Environment: **Snake**
* Grid Size: **5x5**
* Snake Vision: **2**
* RL-Algorithm: **DDPG**
* Learning Rate (Alpha): **0,001**
* Learning Rate (Beta): **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Tau: **0,01**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**


***


* Environment: **Snake**
* Grid Size: **5x5**
* Snake Vision: **2**
* RL-Algorithm: **SAC**
* Learning Rate (Alpha): **0,001**
* Learning Rate (Beta): **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Tau: **0,01**
* Reward Scale: **5**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**


***

* Environment: **Snake**
* Grid Size: **5x5**
* Snake Vision: **2**
* RL-Algorithm: **DDDQN**
* Learning Rate: **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Epsilon Start: **1**
* Epsilon Decrease: **0,0001**
* Epsilon Min: **0,05**
* Tau: **0,01**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**


***

* Environment: **Snake**
* Grid Size: **9x9**
* Snake Vision: **3**
* RL-Algorithm: **SAC**
* Learning Rate (Alpha): **0,001**
* Learning Rate (Beta): **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Tau: **0,01**
* Reward Scale: **5**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**

***


* Environment: **Breakout**
* Paddle Size: **15**
* RL-Algorithm: **DDDQN**
* Learning Rate: **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Epsilon Start: **1**
* Epsilon Decrease: **0,00001**
* Epsilon Min: **0,05**
* Tau: **0,01**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**


***

* Environment: **Breakout**
* Paddle Size: **15**
* RL-Algorithm: **SAC**
* Learning Rate (Alpha): **0,001**
* Learning Rate (Beta): **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Tau: **0,01**
* Reward Scale: **2**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**


***

* Environment: **Pong**
* RL-Algorithm: **DDDQN**
* Learning Rate: **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Epsilon Start: **1**
* Epsilon Decrease: **0,0001**
* Epsilon Min: **0,05**
* Tau: **0,01**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**


***

* Environment: **Pong**
* RL-Algorithm: **SAC**
* Learning Rate (Alpha): **0,001**
* Learning Rate (Beta): **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Tau: **0,01**
* Reward Scale: **10**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**


***

* Environment: **Pong**
* RL-Algorithm: **DDPG**
* Learning Rate (Alpha): **0,001**
* Learning Rate (Beta): **0,001**
* Gamma: **0,99**
* Batch Size: **32**
* Tau: **0,01**
* Layer 1 Neurons: **64**
* Layer 2 Neurons: **32**

