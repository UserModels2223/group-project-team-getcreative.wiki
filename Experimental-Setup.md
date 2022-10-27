# Experimental Setup

Our project will be about using visual feedback in order to improve a retrieval test for English-to-Swahili translation.
With our experiment we will attempt to create a user model of our participants. This user model will show whether a specific participant benefits from visual information during a recall test, or whether their recall rate is better without this information. 
The aim is to have approximately 10 participants from varying ages for this experiment. The participants are not allowed to have any prior knowledge of the Swahili language and are expected to control the English language to such a degree that the definition of simple nouns are known.
These participants will be presented with English-to-Swahili translational facts using the SlimStampen framework. For the first 10 (newly presented) facts there is a 50 percent chance that it is presented with additional visual information. This gives our model time to gather information about the participant. After these 10 trials the model uses the sigmoid activation function to decide whether to present a new translational fact with or without additional visual information. If the participant performed better with visual information, the activation will be higher and the chance that the model also adds visual information to a new fact is higher.

 
