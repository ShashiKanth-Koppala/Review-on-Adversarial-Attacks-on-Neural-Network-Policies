# Review-on-Adversarial-Attacks-on-Neural-Network-Policies
The goal of the paper I have replicated is to investigate the vulnerability of neural
network policies in reinforcement learning to adversarial attacks at test time.While
adversarial examples have been extensively studied for image classification, this
paper is the first to examine their effectiveness against reinforcement learning
policies and vulnerability across different training algorithms (DQN and PPO).I
have applied Fast Gradient Sign Method (FGSM) with different norm constraints
to generate adversarial perturbations in both white-box and black-box settings
on the the Atari game of Pong.Results show that neural network policies are
highly susceptible to adversarial perturbation and that adversarial examples can
successfully transfer between different policies.We find that regardless of the task or
training algorithm used, all policies are vulnerable to adversarial attacks, requiring
careful usage of neural networks in the field of RL.
