### Where Does Knowledge Live?

- **Parameters as Encoded Knowledge (Implicit Storage)**
	- **Distributed Representations:** Unlike a relational database where a fact is stored in a discrete row or address, neural networks store knowledge "holographically" across dense floating-point tensors (weights). A single concept is represented by a unique activation pattern across thousands of neurons (**superposition**), making it robust but difficult to edit precisely.
	- **Compression via Optimization:** Training is effectively a lossy compression algorithm. Through techniques like backpropagation, the model minimizes a loss function to "bake" the statistical correlations of a massive dataset into the network topology.

- **The Fundamental Question: How do we give AI systems access to the right knowledge at the right time?**
	- The core engineering challenge is bridging the gap between this **static, compressed representation** (the frozen model weights) and the need for **dynamic, precise runtime context** (inference).
