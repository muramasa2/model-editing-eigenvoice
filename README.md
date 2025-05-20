# Eigenvoice Synthesis based on Model Editing for Speaker Generation

**Paper**: [arxiv]()  
**Authors**: Masato Murata 1,2, Koichi Miyazaki 1, Tomoki Koriyama 1, Tomoki Toda 2  
**Affiliation**: 1. CyberAgent, Japan, 2. Nagoya University, Japan

**Abstract**: Speaker generation task aims to create unseen speaker voice without reference speech. The key to the task is defining a speaker space that represents diverse speakers to determine the generated speaker trait. However, the effective way to define this speaker space is still unclear. Eigenvoice synthesis is one of the promising approaches in the traditional parametric synthesis framework, such as HMM-based one, which defines a low-dimensional speaker space using pre-stored speaker features. This study proposes a novel DNN-based eigenvoice synthesis method via model editing. Unlike prior methods, our method defines a speaker space in the DNN model parameter space. By directly sampling new DNN model parameters on this space, we can create diverse speaker voices. Experimental results showed the capability of our method to generate diverse speakers’ speech. Moreover, we discovered a gender-dominant axis in the created speaker space, indicating the potential to control speaker attributes.
