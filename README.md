# Neural Network with Pure JS

## Description
This project is an innovative exploration into the field of artificial intelligence. It involves the design and implementation of a neural network using only JavaScript, without the aid of any external libraries or frameworks. This approach not only provides a deeper understanding of the inner workings of neural networks, but also offers greater control over the customization and optimization of the network. The project serves as a valuable resource for those interested in machine learning and AI, particularly within the context of web development.

## Recap (2023)

- The project is a single commit from 13/10/2023: a one-layer network (2 inputs, 4 sigmoid outputs) that learns to
  sort points of the plane into four colored quadrants, drawn on a canvas.
- **Status:** inactive, no commits since 13/10/2023. History in [`CHANGELOG.md`](CHANGELOG.md).

## Usage
To use this project, simply open the HTML file in your preferred web browser. No additional steps are required.

## How it works

- `code.js` defines a `NeuralNetwork` class with random initial weights, a sigmoid activation and a training step
  that adjusts each weight by the error times the sigmoid derivative (learning rate 0.1). The bias is still commented
  out.
- The training data are four labeled points, one per quadrant (blue, red, green, purple), with one-hot encoded labels.
- **Start** trains for 10,000 random samples and then classifies 100 random points, drawing each one with the color
  the network predicts over the colored quadrants. **Reset** creates a new network with fresh random weights.

## License
MIT
