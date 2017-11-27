# Stage 1: Let's Start from Here

## Task Description

In this stage, our target is to verify the possibility of implementing our previous thought: use an Android Web-Socket Server as the master and web clients as slaves. We also need to learn the basic usage of [deeplearnjs](https://deeplearnjs.org/) & [ConvNetJS](http://cs.stanford.edu/people/karpathy/convnetjs/). Tasks in this stage can be divided into 3 parts:

0. Prepare & test the environment of *deeplearnjs*.
1. Implement the distributed computing of single convolution layer, and verify its correctness.
2. Implement the inference of a neural network with a input layer, an output layer and only 1 convolution layer.
3. Implement the inference of a simple CNN.

Now, We are going to go through, in detail, the behaviors of the master and slaves in each part.

## Part 0 (Done)

1. Generate a Vue template for this project.
2. Perform the inference of a simple neuron network such as LeNet on PC's Chrome.
3. Migrate this into an Android device.

## Part 1 (On-Going)

This part seems a quite easy one, however, it is a start of our project, involving many essential operations such as model split and transmission. We will perform the CIFAR-10 classification task in this part and we are going to read parameters from a *Tensorflow* checkpoint file.

### Master

1. Start Web-Socket Server, waiting for slaves, counting the total number of slaves.
2. Read the model from a local file, dividing it into different parts for slaves.
3. Read the data which need to be fed into the Convolution layer, also dividing it into separate parts.
4. Send divided data & model to different slaves.
5. Wait for slaves' result.
6. Collect the result from slaves, getting the final result.
7. Show our result to users.

### Slave

1. Connect to the Master with IP:Port using Web-Socket.
2. Generate the layer according some kind of description (receive from the master or load from a local file).
3. Get data & model from the master.
4. Execute local model.
5. Send result to the master.
