# Week 2: Neural Network training

## Video 2.1: Training a Neural Network

### Key Concepts

* **Three-Step TensorFlow Process**: Training a neural network involves specifying the model architecture, compiling it with a loss function, and fitting it to the training data.
* **Binary Crossentropy**: A loss function used during model compilation specifically tailored for binary classification tasks.
* **Epochs**: A technical term representing the total number of steps or iterations of the learning algorithm (such as gradient descent) run during training.

### Topics Covered

* Introduction to training neural networks using TensorFlow with a handwritten digit recognition example.
* Step 1: Model specification and layer configuration (hidden layers with 25 and 15 units using sigmoid activations, followed by an output unit).
* Step 2: Model compilation with a designated loss function.
* Step 3: Model training via the `.fit()` method over a set number of epochs.

### TensorFlow Training Pipeline Summary

* **Step 1: Model Specification**
* Strings together layers sequentially to define how inference is computed.


* **Step 2: Model Compilation**
* Configures the model by setting up the optimizer and selecting the loss function (e.g., binary crossentropy).


* **Step 3: Model Fitting**
* Executes the training process on input data $X$ and target labels $Y$ using the `.fit()` function.



### Notes

* Developing a conceptual mental model of what happens behind the code lines is essential for effective debugging when machine learning models fail to perform as expected.
* The upcoming videos will explore the internal mechanics of these TensorFlow steps in greater detail.

## Video 2.2: Details of Neural Network Training

### Key Concepts

* **Three-Step Framework**: Neural network training mirrors logistic regression through three core phases: specifying the architecture and inference computation, defining loss and cost functions, and minimizing the cost function.
* **Binary Crossentropy**: The standard loss function used for binary classification tasks (such as handwritten digit recognition of zeros and ones), penalizing incorrect probability predictions.
* **Mean Squared Error (MSE)**: An alternative loss function utilized when solving regression tasks rather than classification.
* **Backpropagation**: The standard algorithm used behind the scenes by deep learning frameworks to compute partial derivatives of the cost function with respect to every network parameter.

### Topics Covered

* Detailed mapping between logistic regression training steps and neural network training steps.
* Breakdown of TensorFlow model compilation using binary crossentropy and mean squared error loss functions.
* How TensorFlow's `.fit()` function handles parameter optimization over specified epochs.
* The evolution of software engineering practices in machine learning from custom scratch implementations to utilizing mature deep learning libraries like TensorFlow and Keras.

### Training Steps Summary

* **Step 1: Specify Computation and Architecture**
* Defines network layers, units, and activations (e.g., hidden layers with 25 and 15 units, output unit with sigmoid activation), establishing how inference and forward propagation are computed.


* **Step 2: Specify Loss and Cost Functions**
* Compiles the model with a loss function (e.g., binary cross-entropy for classification or MSE for regression). The overall cost function $J(\mathbf{W}, \mathbf{b})$ is computed as the average loss across all $m$ training examples.


* **Step 3: Minimize Cost Function**
* Optimizes all weights and biases across every layer using gradient descent, powered automatically by backpropagation during model fitting (`model.fit`).



### Notes

* Understanding the internal mechanics of training (forward propagation, loss computation, and backpropagation) provides a crucial conceptual mental model for debugging when models fail to perform as expected.
* While modern engineers rely heavily on mature libraries like TensorFlow and PyTorch rather than writing custom code from scratch, core theoretical knowledge remains essential for troubleshooting.
* The next video will explore alternative activation functions to replace the standard sigmoid function and enhance neural network performance.

## Video 2.3: Alternative Activation Functions

### Key Concepts

* **Rectified Linear Unit (ReLU)**: An activation function defined as $g(z) = \max(0, z)$, which outputs $0$ for negative inputs and passes positive values unchanged, allowing activations to take on any non-negative value.
* **Linear Activation Function**: An activation function defined as $g(z) = z$ (effectively behaving as if no activation function is applied).
* **Activation Function Choices**: The flexibility to use different mathematical functions per layer to model continuous, non-binary phenomena (such as customer awareness levels).

### Topics Covered

* Limitations of binary/sigmoid activations for continuous, non-negative quantities (e.g., measuring buyer awareness from zero to very large values)
* Definition, mathematical formula, and graphical shape of the ReLU activation function
* Overview of the three primary activation functions: Sigmoid, ReLU, and Linear

### Common Activation Functions Compared

* **Sigmoid Activation Function**
* **Formula**: $g(z) = \frac{1}{1 + e^{-z}}$
* **Range**: Strictly between $0$ and $1$.
* **Use Case**: Best for binary classification output layers where predictions represent probabilities.


* **ReLU (Rectified Linear Unit)**
* **Formula**: $g(z) = \max(0, z)$
* **Range**: $0$ to positive infinity ($[0, \infty)$).
* **Use Case**: Highly popular choice for hidden layers because it avoids flattening out for large positive values, speeding up training.


* **Linear Activation Function**
* **Formula**: $g(z) = z$
* **Range**: Negative infinity to positive infinity ($-\infty$ to $+\infty$).
* **Use Case**: Sometimes used in output layers for regression tasks when predicted values can be negative or arbitrarily large.



### Notes

* The term "ReLU" stands for Rectified Linear Unit, a historical naming convention from deep learning literature.
* Using alternative activation functions like ReLU allows neural networks to model diverse types of data distributions beyond strict $0$ to $1$ probabilities.
* The next video will discuss how to choose between these different activation functions for hidden layers versus output layers.

## Video 2.4: Choosing Activation Functions

### Key Concepts

* **Output Layer Activation Selection**: Choosing the activation function for the final layer based on the nature of the target variable $y$ (binary classification vs. regression tasks).
* **Hidden Layer Default Choice**: Using the **ReLU** activation function as the standard choice for hidden layers due to computational efficiency and mitigation of flat gradient regions.
* **TensorFlow Implementation**: Configuring specific activation functions per layer using parameters like `activation='relu'`, `activation='sigmoid'`, or `activation='linear'`.

### Topics Covered

* Guidelines for selecting output layer activation functions based on ground-truth labels ($y$)
* Why ReLU has become the dominant choice for hidden layers compared to historical sigmoid usage
* Overview of alternative advanced activation functions (LeakyReLU, tanh, swish)
* Introduction to the question of why activation functions are necessary in the first place

### Output Layer Activation Recommendations

* **Binary Classification ($y \in \{0, 1\}$)**
* **Recommended Activation**: Sigmoid
* **Reasoning**: Predicts a probability value between $0$ and $1$.


* **Regression (Unconstrained target: $y$ can be positive or negative)**
* **Recommended Activation**: Linear
* **Reasoning**: Allows network outputs to span all real numbers from negative to positive infinity.


* **Regression (Non-negative target: $y \ge 0$, e.g., house prices)**
* **Recommended Activation**: ReLU
* **Reasoning**: Ensures model outputs remain non-negative (zero or positive).



### Hidden Layers: ReLU vs. Sigmoid

* **ReLU Advantages**
* Faster to compute computationally (requires only `max(0, z)` without exponential operations).
* Only goes flat on one side (left half), whereas sigmoid flattens on both sides, which can severely slow down gradient descent learning.


* **Best Practice**
* Use **ReLU** as the default choice for all hidden layers in modern deep learning applications.



### Notes

* While other activations like LeakyReLU, tanh, or swish exist and can occasionally offer minor performance boosts, ReLU and sigmoid cover the vast majority of practical use cases.
* The next video will explore why non-linear activation functions are mathematically indispensable to neural networks.


## Video 2.5: Why Neural Networks Need Activation Functions

### Key Concepts

* **Linear Collapse**: The mathematical principle where stacking multiple layers using only linear activation functions collapses the entire multi-layer network into a single equivalent linear or logistic regression model.
* **Need for Non-Linearity**: Non-linear activation functions (like ReLU or sigmoid) are essential for allowing neural networks to learn complex, non-linear relationships and features beyond simple straight lines.

### Topics Covered

* Demonstration of why using linear activation functions everywhere renders a deep neural network mathematically equivalent to standard linear regression.
* Explanation of how a network with linear hidden layers and a sigmoid output layer collapses into standard logistic regression.
* The rule of thumb for hidden layer design (avoid linear activations in hidden layers; use ReLU instead).
* Preview of multi-class classification (predicting more than two categories) in the upcoming video.

### Mathematical Collapse of Linear Networks

* **Single/Multi-Layer Linear Network**
* If $g(z) = z$ for all hidden and output units, a network with sequential linear operations (e.g., $a_2 = w_2(w_1 x + b_1) + b_2$) simplifies algebraically to a single linear combination: $w x + b$.
* **Result**: The network loses all multi-layer depth advantages and behaves exactly like basic linear regression.


* **Linear Hidden Layers + Sigmoid Output**
* If hidden layers use linear activations but the final output layer uses a sigmoid function, the entire model collapses into standard **logistic regression**.
* **Result**: The network cannot learn complex hierarchical features.



### Notes

* Non-linear activation functions (such as ReLU) provide the crucial twist needed to unlock the expressive power of deep neural networks.
* The next video will introduce multi-class classification, extending classification beyond binary outcomes (0 or 1) to multiple categories.


## Video 2.6: Multiclass Classification

### Key Concepts

* **Multiclass Classification**: A classification problem where the target variable $y$ can take on more than two discrete categorical values (e.g., recognizing digits $0$ through $9$, diagnosing multiple diseases, or inspecting factory parts for various defect types).
* **Probability Distribution over Classes**: Instead of estimating a single probability for $y = 1$ (as in binary classification), multiclass classification estimates the probabilities for every possible target category simultaneously.

### Topics Covered

* Definition and real-world examples of multiclass classification problems (zip code reading, medical diagnosis, and factory defect inspection)
* Comparison between binary classification datasets and multiclass classification datasets
* Decision boundaries for separating multiple distinct categories in input feature space
* Introduction to the Softmax regression algorithm and its application in neural networks for multiclass problems

### Binary vs. Multiclass Classification

* **Binary Classification**
* **Target Values ($y$)**: Restricted to two discrete classes ($0$ or $1$).
* **Goal**: Estimate the single probability that $y = 1$ given features $\vec{x}$.


* **Multiclass Classification**
* **Target Values ($y$)**: Expands to three or more discrete categories (e.g., $1, 2, 3, \dots, K$).
* **Goal**: Estimate the individual probability for each category ($P(y = 1\vert{}\vec{x}), P(y = 2\vert{}\vec{x}), \dots$) so that all probabilities sum to $1$.



### Notes

* Multiclass classification problems require a specialized output layer formulation to handle multiple categories natively.
* The next video will introduce the Softmax regression algorithm, which generalizes logistic regression to handle multiclass outcomes.


## Video 2.7: Softmax Regression

### Key Concepts

* **Softmax Regression**: A generalization of logistic regression used to handle multiclass classification problems where the target variable $y$ can take on $N$ possible values ($y \in \{1, 2, \dots, N\}$).
* **Softmax Function**: The mathematical operation that converts a vector of raw scores ($z_j$) into a probability distribution where all category probabilities ($a_j$) sum to $1$.
* **Cross-Entropy Loss for Multiclass**: A loss function defined as $-\log(a_j)$ when the true label is $y = j$, heavily penalizing incorrect predictions and incentivizing high probability for the correct class.

### Topics Covered

* Generalizing binary logistic regression (two outputs) to multiclass contexts (four or more outputs)
* Mathematical equations for computing linear terms $z_j$ and activation probabilities $a_j$ in softmax regression
* The property that all output probabilities add up to $1$ by construction
* Defining the loss function and cost function for softmax regression

### Softmax Mathematical Formulation

* **Linear Component**: For each class $j = 1, \dots, N$:

$$z_j = \vec{w}_j \cdot \vec{x} + b_j$$


* **Softmax Activation Function**:

$$a_j = P(y = j \mid \vec{x}) = \frac{e^{z_j}}{\sum_{k=1}^{N} e^{z_k}}$$



*(Note: The sum of all $a_j$ from $j=1$ to $N$ always equals $1$.)*
* **Softmax Loss Function**:
If the true label is $y = j$, the loss is:

$$\text{Loss} = -\log(a_j)$$



### Notes

* When applied to a binary classification problem ($N = 2$), softmax regression simplifies and reduces to standard logistic regression.
* The loss function incentivizes the algorithm to make the predicted probability $a_j$ for the true class as close to $1$ as possible.
* The next video will incorporate softmax regression into a neural network architecture for multiclass classification.




## Video 2.8: Neural Networks with Softmax Output

### Key Concepts

* **Softmax Output Layer**: Placing softmax units in the final layer of a neural network to output probability estimates across multiple classes ($N$ categories, e.g., $10$ digits).
* **Joint Dependency of Softmax Activations**: Unlike element-wise activations (such as sigmoid, ReLU, or linear) where each $a_j$ depends only on $z_j$, every softmax activation $a_j$ depends on *all* linear values $z_1, z_2, \dots, z_N$ simultaneously.
* **Sparse Categorical Crossentropy**: The TensorFlow loss function corresponding to multiclass cross-entropy loss when each training example belongs to a single discrete category (sparse labels).

### Topics Covered

* Extending a neural network from binary output to a 10-unit softmax output layer for handwritten digit classification
* Forward propagation through hidden layers and into a softmax output layer (with explicit layer notation such as $z_j^{[3]}$)
* Key structural difference between softmax and element-wise activation functions
* TensorFlow implementation overview and a warning that a more numerically accurate implementation will be shown next

### Forward Propagation & Softmax Property

* **Hidden to Output Computation (Example: 10 Output Units in Layer 3)**
* Computes linear values $z_1^{[3]}, z_2^{[3]}, \dots, z_{10}^{[3]}$ using previous activations $\vec{a}^{[2]}$ along with layer parameters $\vec{w}_j^{[3]}$ and $b_j^{[3]}$.
* Converts them into probabilities $a_1^{[3]}$ through $a_{10}^{[3]}$ via softmax so they sum to $1$.


* **Why Softmax Is Different from Element-Wise Activations**
* Standard activations compute $a_j = g(z_j)$ independently for each unit.
* Softmax computes each probability using the full sum $\sum_{k=1}^{N} e^{z_k}$ in the denominator, tying every output $a_j$ to all $z$ values in that layer.



### TensorFlow Implementation Notes

* **Architecture & Loss**: Uses hidden layers (e.g., 25 and 15 ReLU units), a 10-unit softmax output layer, and `SparseCategoricalCrossentropy` as the loss function ("categorical" for multiple classes, "sparse" because each example has a single class label).
* **Important Caveat**: The direct softmax-in-output-layer code shown here works conceptually, but a recommended alternative formulation in the next video improves numerical accuracy in TensorFlow.

### Notes

* Each item in a multiclass dataset belongs to one category at a time rather than multiple categories simultaneously, which is why the label representation is termed sparse.
* The next video introduces a refined TensorFlow implementation for better numerical precision when training softmax neural networks.




## Video 2.9: Improved Implementation of Softmax

### Key Concepts

* **Numerical Round-Off Error**: Small inaccuracies introduced by computers because floating-point numbers have finite memory and precision, depending on how algebraic expressions are evaluated step-by-step.
* **Logits**: The raw linear output values ($z$) produced by a layer before applying an activation or softmax function.
* **`from_logits=True`**: A TensorFlow loss function argument indicating that the model's output layer produces raw linear values ($z$) rather than probabilities, allowing TensorFlow to combine and rearrange activation and loss calculations for greater numerical accuracy.

### Topics Covered

* How different algebraic evaluations of the same expression (e.g., $2/10{,}000$) can produce floating-point round-off errors
* Reducing numerical round-off error in both logistic regression and softmax neural networks by letting TensorFlow combine the activation and loss computation
* How to configure the output layer (`activation='linear'`) and loss function (`from_logits=True`) in TensorFlow
* Obtaining actual probability predictions after training when the output layer outputs logits instead of probabilities

### Recommended TensorFlow Pattern for Numerical Stability

* **Output Layer Configuration**
* Use a **linear** activation function (`activation='linear'`) so the output layer outputs raw logits ($z_1, \dots, z_N$) instead of intermediate probabilities.


* **Loss Function Configuration**
* Pass `from_logits=True` into the loss function (such as `BinaryCrossentropy(from_logits=True)` or `SparseCategoricalCrossentropy(from_logits=True)`).
* Allows TensorFlow to rearrange mathematical terms and avoid extreme values from $e^z$ or $e^{-z}$ (very large or very small numbers).


* **Getting Probabilities at Inference Time**
* Because the network outputs logits ($z$) rather than probabilities ($a$), apply the corresponding activation/softmax function afterward (e.g., passing logits through `tf.nn.softmax(...)` or sigmoid) when actual class probabilities are needed.



### Notes

* Using `from_logits=True` is conceptually equivalent to computing activations separately first, but is more numerically accurate—especially for softmax—at the cost of slightly less direct/readable code.
* The next video introduces **multi-label classification**.





## Video 2.10: The Adam Optimization Algorithm

### Key Concepts

* **Adam (Adaptive Moment Estimation)**: An advanced optimization algorithm that dynamically adapts learning rates during training, typically converging faster than standard gradient descent.
* **Per-Parameter Adaptive Learning Rates**: Instead of using a single global learning rate across all parameters, Adam maintains separate adaptive learning rates ($\alpha_1, \alpha_2, \dots$) for each individual weight and bias.
* **Direction-Based Adaptation**: Increases the effective step size when a parameter moves consistently in the same direction, and decreases it when a parameter oscillates back and forth.

### Topics Covered

* Limitations of fixed learning rates in standard gradient descent (slow progress when too small; oscillation/overshooting when too large)
* Intuition behind how Adam adjusts learning rates per parameter
* Configuring Adam in TensorFlow (`tf.keras.optimizers.Adam(learning_rate=1e-3)`) during model compilation
* Why Adam is widely used as a default optimizer in practice

### How Adam Adapts Learning Rates

* **Consistent Direction (Smooth Progress)**
* When a parameter repeatedly updates in roughly the same direction, Adam increases its learning rate to move faster toward the minimum.


* **Oscillating Behavior (Bouncing Back and Forth)**
* When a parameter alternates directions across steps, Adam reduces its learning rate to dampen oscillation and follow a smoother path.



### TensorFlow Usage & Practical Notes

* **Model Compilation**: Passed via the `optimizer` argument in `.compile(...)`, such as `optimizer=tf.keras.optimizers.Adam(learning_rate=1e-3)`.
* **Initial Learning Rate Tuning**: A default like `1e-3` ($10^{-3}$) is a common starting point, and testing a few larger or smaller values can still speed up training, though Adam is generally more forgiving than basic gradient descent.
* **Industry Practice**: Widely favored over plain gradient descent for training neural networks due to faster convergence.
* **Up Next**: Exploring alternative neural network layer types.



## Video 2.11: Additional Layer Types (Convolutional Layers)

### Key Concepts

* **Dense Layer**: A standard neural network layer where every neuron receives inputs from *all* activation values in the preceding layer.
* **Convolutional Layer**: A specialized layer where each neuron looks at only a limited, localized window or region of the input (such as a small rectangular patch of an image or a time window of a signal) rather than the entire input.
* **Convolutional Neural Network (CNN)**: A neural network architecture composed of one or more convolutional layers, frequently used for spatial or sequential data like images and time series.

### Topics Covered

* Contrast between dense layers and convolutional layers
* Intuition behind convolutional layers using 2D image inputs (handwritten digits) and 1D time-series inputs (ECG / EKG signals)
* Computational and generalization benefits of localized receptive fields
* Modern neural network architectures built by combining different layer types (e.g., Transformers, LSTMs, attention models)

### Dense vs. Convolutional Layers

* **Dense Layer**
* **Connectivity**: Each neuron connects to every activation from the prior layer.
* **Behavior**: Full global connectivity across all features/units in the previous layer.


* **Convolutional Layer**
* **Connectivity**: Each neuron attends only to a restricted local region/window (e.g., $x_1\text{–}x_{20}$, $x_{11}\text{–}x_{30}$, etc. along a 100-point ECG signal).
* **Advantages**: Faster computation, reduced need for training data, and lower risk of overfitting.
* **Design Choices**: Window size per neuron and number of units per layer.



### Notes

* Convolutional layers are not required for completing the course assignments, though the intuition helps explain how specialized layers improve performance on structured data.
* Modern deep learning research frequently focuses on designing new layer types and stacking them as modular building blocks (such as in Transformers, LSTMs, and attention mechanisms).
* This concludes the required videos for the week, leading into practical advice for building machine learning systems next week.
