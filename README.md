<img width="637" height="98" alt="image" src="https://github.com/user-attachments/assets/37c0a655-6ca1-4be9-936d-a49c980cb4d2" /># SC_Documentary-Website

## Introduction
Having been introduced to the 7-DoF AgileX NERO robotic arm and its safety constraints, we sought to understand:

- Website design for documentation purposes
- Action Chunking with Transformers and its limitations
- Python environment for dependency/version management and isolation
- OnShape software for 3-D design and laser cutting corresponding to the use of the robotic arm in presentation
- AI-enhanced coding of interactive minigames 


## Introduction to ALOHA (A Low-Cost Open-Source Hardware System for Bimanual Teleoperation)
Consists of the ViperX robot [follower] and a teleoperation system, involving a WindowX robot [leader] for joint-space mapping. 
Teleoperation system: joint-space mapping using a smaller robot instead of task-space mapping. 
Why is this effective?
Less computation, less latency + high-bandwidth control.
Weight of robot prevents the user from moving too fast, dampening small vibrations.
https://arxiv.org/html/2011.02508v1
Joint-space mapping: synchronises arm motion (human) to a robots’ internal joints. 
Task-space mapping: synchronises the arm’s ‘position’ with that of the robot via kinematic scaling.

## Action chunking
The policy predicts a chunk of future actions -- typically 50-100 timesteps -- rather than a single next action. This action chunking reduces compounding error, which is the main failure mode of naive behavioral cloning where small prediction mistakes accumulate over a trajectory.

When a policy predicts one action at a time, small errors nudge the robot into situations slightly unlike anything it saw in training, where its next prediction is a little worse, and these mistakes compound until the robot drifts off course. By predicting a coherent chunk of actions at once, the policy produces smoother motion and shortens the effective decision horizon, which reduces how quickly errors can accumulate.
![Alt text](https://i.postimg.cc/4y9WJg8W/image.png)

### Problems with current robots
With the robots themselves: Fine manipulation tasks are difficult and expensive, requiring accurate sensors and careful calibration. 

→ Solution: Use end-to-end imitation learning to enable low-cost and imprecise hardware to perform these tasks via teleoperation! 2 components of the system: 

#1 Teleoperation system + #2 Imitation learning algorithm
Why is this effective? A closed-loop policy can react instead of having to ‘anticipate’ the reactions of the environment. 
Analogy: Humans don’t have super precise proprioception/dexterity/coordination, but we can do tasks involving complex physics/actions relatively mindlessly (ie. opening a bottle!) because we react to the different positions of the cap and the lid instead of trying to anticipate where it moves

### Problems with this solution 
Performance of the policy depends on training data distribution.
Imitation learning brings its own problems: 

---> ‘Compounding error’, where small errors → large differences in state. Specifically, temporally correlated cofounders/noise, which is time specific ‘noise’ that affects the data collected (data = action).
Analogy: Flying a drone in strong wind, then using the same measurements to fly the drone in non-windy conditions. https://proceedings.mlr.press/v162/swamy22a/swamy22a.pdf

→ Solution: Action Chunking with Transformers (ACT), an imitation learning algorithm predicting actions in chunks, instead of the standard ‘one action at a time’ method. Utilises data collected by ALOHA.

Why is this effective? 
Reduces the effective horizon of the task, mitigating compounding errors. Because there are fewer decisions for the robot to make, with the robot effectively using one set of data to execute 10 moves instead of 10 sets, the compounding effect of an error decreases. Prevents the ‘snowballing’ effect!

Pipeline of training ACT? 
Collect human demonstrations: joint positions of leader robot (from human operator).
Train ACT to predict a sequence of future actions given current observations.
→ Solution: (part of ACT) Temporal ensembling, where the robot queries the policy more frequently (at every timestep), and averages the overlapping action chunks. This prevents jerky robot motion when a new environment observation is input every ? steps.

---> Modelling human data: Learning from noisy human demonstrations, where humans can use different trajectories to solve the same task, affecting the ‘data’ collected by the ALOHA.
Attempted to solve by using the action chunking policy as a generative model, to generate an action sequence based on current observations.
But when swapping from scripted to human data on ACT, there was a drop in performance, causing the imitation learning to become harder.

### Other limitations wrt ACT
![Alt text](https://i.postimg.cc/W4Nr3nHb/image.png)
→ Hardware: strength/amount of torque able to be generated by relatively weaker robotic arms (due to affordability of system)

→ Software: perception of optically challenging (hard to be perceived) objects, ie. transparent, similar colour) > confusing for system

LINK: dependent on camera quality > input information!
![Alt text](https://i.postimg.cc/TYbsxrF2/image.png)

## Python environments
A Python environnment refers to a self contained directory tree, isolated environment on your laptop which helps to manage project specific dependencies without affecting other projects/original global installation. It has its own Python interpreter for different language vers anbd set of installed packages.

It can be formulaically expressed such that another individual can run the code exactly to have a precise matching environment (environment management). Projects are thus more portable and reproducible -> can be utilised on different devices without reading error. It also prevents package version conflicts between projects, due to constant updates in both the Python programming language and in improved package versions (dependency management). It enables testing with Python versions while keeping the systemic Python installation free of unpredictable error.

In the applications of the robotic arm, lack of consistent digital environment may give rise to deployment errors, especially on different devices and at different time periods where updates have been made. 


## 3-D printing and laser cutting
![Alt text](https://i.postimg.cc/kgXBvbj8/image.png)

Using of OnShape to formulate both 2-D and 3-D designs with setting of exact dimensions. For the Universal Laser Systems interfaces, the Universal Control Panel (UCP) and Laser System Manager (LSM), it involves the uploading of a DXF file to the computer and the modification of power, speed and PPI (pulses per inch). This enables us to cut differently coloured lines, fully cut through or raster engrave. 

One limitation encountered was aligning the uploaded file to the correct spatial positioning on the material being cut. As the image layout shifts from the original document to the Laser Systems interface, the pointer has to be manually corrected, which may give rise to inconsistency in printing due to visual error, as well as additional time taken. The dimensional accuracy is not as high as anticipated.
![Alt text](https://cdn.shopify.com/s/files/1/0575/4034/6040/files/universal-features-2.jpg?v=1725526377)

Another limitation we encountered was the inability to precisely match the edges of cut acrylic in creating notches. In order to correct for this, we found that the design had to be adjusted for kerf, which describes the material removed by a tool (laser cutter). The kerf, which in laser cutting is the gap of material removed by the beam, varies based on the material being cut, the thickness of the material, and the settings used, such as speed, power and PPI. As the beam runs along the center of the path, it removes material from either side of the line rather than directly beneath the line as per the design. Rather than directly apply a Kerf offset, which would expand or shrink the border to ensure the edges are perfectly matched based on if the Kerf Offset values are positive (expand border) or negative (shrink border), we adjusted for this for aspects such as the gap for the robotic arm's clamp, manually decreasing the border printing size.

![Alt text](https://docs.lightburnsoftware.com/2.2/img/Diag-Kerf-Overview.png)
![Alt text](https://docs.lightburnsoftware.com/2.2/img/Diag-Kerf-OffsetComparison.png)

## Daisy-chaining in industrial sensors
![Alt text](https://robotis.us/cdn/shop/articles/dxl-actuator-5-1_d780a6ea-fca2-46e6-84f0-fb0f060d0c0e.png?v=1782882860)
![Alt text](https://cdn.shopify.com/s/files/1/0668/4160/8391/files/YG_blog_image_5b54c59c.jpg?v=1778756768)

Daisy chaining describes a configuration where devices are connected in sequence or a chain, where each device connects to the next. In this case, multiple joint actuators (smart servos) can be linked and the entire chain can be controlled through one communications line, without each servo being individually connected to the main controller. Servo motors are high-precision control devices that help convert electrical signals into precise mechanical movement. After the NERO arms are connected via CAN bus with a CAN communication cable, the controller sends data packets over the shared CAN bus with each joint actuator having its own unique ID stored in its memory and local motor control ensuring it only reacts to commands addressed to it.

The main advantage of the system is reducing cable clutter due to the lower wire bulk, as only one central cable is needed. Additionally, scalability is more accessible given that the system does not need to be rewired in order to add a device to the end of the daisy chain. Troubleshooting and maintenance is often easier due to the streamlined wiring layout instead of point-to-point wiring (connecting components directly via wires soldered to each other, tube sockets, jacks or terminal strips).

However, due to the single connection along the chain, any one intermediate disconnecting will disconnect devices further down the chain, since each device receives power or data from the previous device and passes it to the next. Signal integrity can also be reduced due to the signal being passed through multiple devices, as opposed to each device being connected individually. The singular data pathway also limits the shared bandwidth, which may reduce resolution and processing speed. While devices can be connected to the end to the chain, there exists the requirement that they must be hardware compatible with compatible pass-through ports.

## Autoencoder systems
An autoencoder network is essentially 2 connected networks, #1 encoder and #2 decoder. An autoencoder is a neural network trained to compress input data into a compact code and then reconstruct the original input from that code.
* How does it work? The encoder takes an input, converts it to a smaller, denser representation (encoding), and the decoder converts it back to the original input. Reconstruction of the input, basically! It’s trained to discover hidden patterns in unlabelled data
  * Reconstruction loss: discrepancy between the original input and the output generated by the decoder. This can be measured by the reconstruction loss function!
* For use: Discovers latent variables of input data using ML. During training, it learns which latent variables can be used to accurately reconstruct the input, e.g. feature extraction (data compression, image denoising, anomaly detection, facial recognition).
  * CVAEs (conditional) and AAEs (adversarial) adopt autoencoder architecture for use in generative tasks, like image generation or generating time series data.
* Autoencoder vs Encoder-decoder frameworks: Autoencoders are a type of encoder-decoder model that’s considered to engage in ‘self supervised learning’. The former is generally reconstructive, while the latter’s output is different from the input.

### VAE (variational autoencoder)
This refers to generative models that learn a smooth, probabilistic latent space to generate new data in the form of variations of the input data they’re trained in. It enables the specific alteration of data to obtain variations on existing data. Note that these variations are ‘random’; they just ‘look like’ the training data.
* CVAE: conditional variational autoencoder. It generates an action sequence conditioned on current observation, and acts like an encoder-decoder with conditions. It adds condition labels (in input) to control what data is generated, where you can control the type of output you get!
* VAE vs CVAE:
  * VAE: input (data) → output (random, looks like the input data, albeit with random variations)
  * CVAE: input (data + condition) → output (constrained by condition set)

### Link to ACT
ACT is trained as a conditional VAE (CVAE)! The encoder of the CVAE compresses the action sequence and joint information to generate an action sequence conditioned on current observations. CVAE has an encoder-decoder as it’s an autoencoder. The decoder portion of the CVAE is the policy in question. The condition is the camera and joint information, while the style variable is the code that shows how the human moves during the teleoperation demonstration.

## Latent space
Latent space: compressed representation of data points preserving only essential features that inform the input data’s underlying structure, expressing complex data in efficient and meaningful ways. Collectively, latent variables of a given set of input data is known as latent space.
* Space: specific mode of mapping, comparing, sampling data points. Input = possibilities included in input data, output = possibilities for output.
In machine learning, data points are represented (embedded) numerically, oftentimes as vectors, and are called vector embeddings. 
These vector embeddings are often used as input by ML algorithms.
* Vector embedding space = space where data points are compared by vectors.
* Latent variables: underlying characteristics that inform how data is distributed, but is often not observable.
* Analogy: something that influences the measured variable but that goes unmeasured.

## Machine learning and types
1. Supervised machine learning
Model is trained on a labelled dataset, ie. target/outcome variable is known.
> Example: training a model to predict whether an animal is a cat or a dog based off labelled cat/dog pictures.
2. Unsupervised machine learning
Model draws inferences from unlabelled datasets to facilitate exploratory data analysis (find hidden patterns, groups, relationships) to enable pattern recognition and predictive modelling. ie. cluster analysis, dimensionality reduction techniques and association rule learning.
> Example: grouping labelless customer data into customers of similar groups based on purchase behaviour.
. Self-supervised machine learning
Models generate their own labels from raw data, learning by predicting parts of data from other parts. 
ie. autoencoders, masked modelling.
> Example: predicting masked words in sentences by using surrounding context as supervision, helping them to learn language without labelling.

## Physical environment for robotic arm operation
![Alt text](https://i.postimg.cc/hPBRWvGR/image.png)
![Alt text](https://i.postimg.cc/C1qX9pT8/image.png)
> Most important factors regarding keeping the environment constant were the table texture and the camera orientation. The paper posits that this is due to the fact that these 2 factors are continuous by nature, learning to a generalisation gap (difference between new environment and old).
<img width="637" height="98" alt="image" src="https://github.com/user-attachments/assets/f3b05842-3ad0-4b42-bd6b-b5f1f4315731" />
<img width="632" height="124" alt="image" src="https://github.com/user-attachments/assets/8470bd37-db1f-46b2-8421-88483172de09" />
> Observation space matters: The environment is important, especially the camera quality, and pixel shift randomization. Temporal abstraction (in the context of ACT, action chunking) effectiveness is emphasized. In imitation learning, the diversity/number of environments it’s exposed to matters more than the absolute number of demonstrations.
