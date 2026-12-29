---
title: "Machine Learning Explained in 27 Minutes"
source: "https://www.youtube.com/watch?v=w073xC1JBos"
author:
  - "[[Codist]]"
published: 2026-11-25
created: 2026-12-29
description: "🎙️ Try Fish Audio and save 50% on the Annual Subscription 👉 https://fish.audio/?fpr=codist👨‍💻 Try out my new fav place to learn how to code : https://scr..."
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=w073xC1JBos)

## Transcript

### What Is Machine Learning?

**0:00** · Machine learning is fascinating.

**0:02** · Multiply a few billion numbers together and it's writing your code, predicting how proteins fold, and beating world champions at games we invented. What the heck is going on here? Normally, to make a computer do something, you write the rules yourself. If this happens, do that. But try writing the rules for is this a cat? Pointy ears, so does a fox.

**0:23** · Four legs, so does your dog. You'd be writing if statements until the heat death of the universe. Machine learning flips this around. Instead of giving the computer rules, you give it examples, lots of them, and it figures out the rules by itself. That's it. That's the whole field. Everything else in this video is just details on how to actually pull that off without everything catching fire. And spoiler, most of those details are matrix multiplication.

### AI vs Machine Learning vs Deep Learning

**0:49** · Now, AI or artificial intelligence is the big umbrella. Any computer doing something that seems smart, even a chatbot running on handwritten rules.

**0:58** · Machine learning is the part of AI that learns from data instead. And deep learning is machine learning with giant neural networks, the stuff behind ChatGPT, like nesting dolls. Deep learning inside machine learning inside AI. It all starts with data, like a lot of it. A data set is basically just a giant table, like this one. Every row is one example called a sample, and every column is a feature, so some measurable property of that example. If you want to predict house prices, the features might be the size, the number of rooms, and the distance to the nearest supermarket.

### Datasets, Features & Labels

**1:31** · The thing you want to predict, the price, is called the label or target.

**1:35** · And real data is messy. Values are missing, some are typos, and someone listed a mansion for $1. That's an outlier. Fixing all of this is called data cleaning, and it's a huge part of the real job because garbage in, garbage out.

### Turning Everything Into Numbers

**1:50** · But computers don't understand houses or cats or feelings. They understand numbers, so everything has to become numbers. An image is a grid of pixels where every pixel is three numbers from zero to 255 for how much red, green, and blue it has. Sound is just a long list of numbers measuring air pressure tens of thousands of times per second. A category like a house is city becomes one column per city with a one in the right one and zeros everywhere else.

**2:18** · That's called one hot encoding. And text? We'll get to text. A single number is called a scalar. A list of numbers is a vector. A grid of numbers is a matrix.

**2:29** · And anything with more dimensions like a color image is called a tensor. Yes, that's where TensorFlow got its name. So every sample is really a list of its features called a feature vector, which is just a point in space. Two features, a point on a 2D plot. 1,000 features, a point in 1,000 dimensional space, which you can't imagine, but don't worry, nobody can. Machine learning in a nutshell is finding patterns in where these points are. Now that we have data, we need something that actually learns from it.

### Models, Parameters & Linear Regression

**2:58** · That something is called a model, which is just a fancy word for a mathematical function. Data goes in, a prediction comes out. Inside every model are adjustable numbers called parameters, kind of like the knobs on a mixing board. Learning or training just means turning those knobs until the predictions are good. And once it's trained, actually using it to make predictions is called inference. The simplest model of all is linear regression, which is literally just a straight line. Y equals W times X plus B. W is called the weight and controls how steep the line is.

**3:29** · B is called the bias and shifts it up or down. Give it the size of a house and it predicts the price. But how do we know if our line is any good? We need to measure how wrong it is, which is the job of the loss function. For numbers, the classic is the mean squared error. For every house, take the difference between the predicted and the real price and square it. So negative errors don't cancel out positive ones and big mistakes get punished extra hard. Then average them all. Congratulations. You now have one single number that tells you how bad your model is.

### Loss Functions

**3:59** · And with that, the entire goal of machine learning becomes beautifully simple. Make number go down.

**4:06** · Do that with a big enough model and millions of hours of people talking and something kind of spooky happens. It learns to talk, like really talk. Listen to this.

**4:16** · Hi Sam.

### Fish Audio Drama 3 (Sponsor)

**4:17** · I see your flight got canceled. I'm so sorry.

**4:21** · My sister's wedding is tomorrow.

**4:24** · Please don't put me on hold.

**4:27** · No hold.

**4:29** · Oh, one seat left at 6:00 a.m. Want it?

**4:33** · Yes. Yes. Book it.

**4:36** · Done. Your boarding pass is on your phone.

**4:39** · Thank you.

**4:41** · Nobody recorded a word of that. It's one script performed by Drama Three, Fish Audio's most emotive model yet. And Fish Audio is sponsoring this video. Here's the thing. Most AI voices just read a script, but Drama Three performs it. There's no fixed list of emotion tags.

**4:59** · You just describe how a line should feel in plain language inside square brackets in any of its 83 languages. Change it mid sentence, drop a laugh \[laughter\] or a pause exactly where it happens, or wrap a single word to control just that word. Give each character a voice and it performs the whole scene in one pass so the timing and the back and forth feel like a real conversation, not lines stitched together. Love a take except one line? Retake just that line.

**5:26** · Everything else stays exactly as it was.

**5:28** · That's huge for audiobooks and game dialogue. It holds the same voice and character through a long script and can even switch languages mid sentence. It's open weights, so it's all on Hugging Face and you can try it right now on Fish Audio's website, apps, or API. And speaking of API, I've got good news for you. The Drama Three API is 80% off through November. That's roughly 12 hours of speech for 10 bucks. Links in the description and the pinned comment.

### Gradient Descent & Learning Rate

**5:54** · Go make your agents way more dramatic and natural using Drama Three from Fish Audio. Okay, back to our little line. With only two parameters, you could just try random values and see what sticks.

**6:05** · But modern models have billions of parameters, and trying random combinations would take longer than the universe has existed. Luckily, there's calculus. Imagine every possible combination of parameters as a location on a landscape like this, where the height is the loss. Somewhere down there is the lowest valley, the best possible model. The problem is you're blindfolded. All you can feel is the slope under your feet. This slope is called the gradient, and it points in the direction where the loss goes up the fastest.

**6:33** · So to make number go down, you take a small step in the opposite direction. Then you feel the slope again and take another step. This is called gradient descent, and it's how pretty much every model you've ever heard of is trained. How big each step is is set by the learning rate. Too small and training takes forever. Too big and you overshoot the valley, bounce around like a pinball, and your loss turns into NaN, short for not a number, the three scariest letters in machine learning.

### SGD, Adam & Hyperparameters

**7:01** · And the landscape is full of local minima, small dips that feel like the bottom but aren't. Also, calculating the gradient over the entire data set for every single step is painfully slow. So instead, you grab a small random chunk called a mini-batch and estimate the gradient from that. It's noisier but way faster, and the noise can even shake you out of bad spots. This is called stochastic gradient descent, which is a fancy way of saying random gradient descent. One full pass through the training data is one epoch, and you usually train for many of them.

**7:31** · Smarter optimizers like Adam add momentum, so you roll downhill like a ball and blast through small bumps, and they adapt the step size for every parameter. Adam is the go-to default for almost everything.

### Supervised Learning: Regression & Classification

**7:44** · Settings like the learning rate, the batch size, and the number of epochs aren't learned by the model. You pick them yourself. These are called hyperparameters, and choosing them is half science, half dark magic. Usually, you just try lots of combinations and keep the best. What we've been doing so far, learning from examples where we already know the right answer, is called supervised learning, and it comes in two flavors, Regression, where you predict a number, like a price, and classification, where you predict a category, like spam or not spam.

**8:12** · For classification, a classic is logistic regression, which, despite its name, is used for classification because naming things is hard. It calculates the same weighted sum as before, but squashes it through a sigmoid function, an s-shaped curve that turns any number into a value between zero and one. That's a probability. 0.97 means I'm 97% sure this is spam. Pick a threshold, like 0.5, and everything above it is spam.

### Accuracy, Precision, Recall & F1

**8:41** · For more than two classes, there's softmax, which takes a list of raw scores and turns them into probabilities that add up to 100%. To train it, you use cross-entropy loss, which punishes the model harder the more confident it was in the wrong answer. Being 99% sure that a cat is a dog, that's going to hurt. But how do you know if your classifier is actually good? The obvious answer is accuracy, the percentage of predictions it got right. But accuracy can lie. Say you build a fraud detector and only one in a thousand transactions is fraud. That's called class imbalance.

**9:13** · A model that just says not fraud every single time is 99.9% accurate and completely useless. That's why you use a confusion matrix, which counts four things. True positives, where it correctly caught fraud. True negatives, where it correctly let a normal purchase through. False positives, where it cried wolf on an innocent customer. And false negatives, where the fraud slipped right past it. From this, you get precision.

### K-Nearest Neighbors & Decision Trees

**9:38** · Of everything I flagged, how much was actually fraud? And recall, of all the actual fraud, how much did I catch?

**9:45** · Improving one usually makes the other worse, so the F1 score combines both into a single number. Okay, but straight lines can only do so much. Luckily, there's a whole zoo of algorithms. One of the simplest is k-nearest neighbors. To classify a new point, it looks at the k closest points in the training data and takes a majority vote, kind of like judging someone by their five closest friends. It doesn't even really train.

### Overfitting vs Underfitting

**10:10** · It just memorizes everything, which makes it slow at predicting. Another classic is the decision tree, which is basically a game of 20 questions. Is the sender in your contacts? No. Does the email contain the words free crypto?

**10:23** · Yes. Spam. At every step, the algorithm picks the question that splits the data most cleanly. Decision trees are easy to understand, but let them grow deep enough and they'll make a separate rule for every single training example. They get 100% on the training data, then completely fall apart on anything new.

**10:41** · This is called overfitting, and it's the biggest enemy in machine learning. It's like a student who memorized the answers to the practice exam, but didn't actually learn anything. The opposite, a model too simple to even capture the pattern, is called underfitting. This is why you never test a model on the data it trained on. Instead, you split it.

### Random Forests & Gradient Boosting

**11:00** · Most of it is training data, some is validation data which you use to tune your hyperparameters, and some is test data which you lock away and only touch once at the very end. The balance between overfitting and underfitting is called the bias-variance tradeoff. Too simple and the model keeps making the same mistakes. Too flexible and it changes completely with every little change in the data. The sweet spot is generalization, doing well on data it has never seen, which is the entire point.

### Unsupervised Learning: Clustering & PCA

**11:29** · One way to get there is to stop trusting a single model. A random forest trains hundreds of decision trees, each on a random slice of the data and features and lets them vote. Each tree is kind of dumb on its own, but their mistakes cancel out. This is called an ensemble, the wisdom of the crowd but for models. Gradient boosting goes one step further.

**11:50** · It builds trees one after another where every new tree tries to fix the mistakes of the ones before it. Libraries like XGBoost are so good at this that on spreadsheet-style data, they still often beat fancy deep learning. Everything so far needed labels, but labeling data is slow, boring, and expensive, and most of the world's data has no labels at all.

**12:10** · Learning from that is called unsupervised learning, where the model has to find structure all by itself. The classic example is clustering, like K-Means. Drop K random center points, assign every data point to its closest center, move each center to the middle of its points, and repeat until nothing changes. Boom! Your customers are now automatically sorted into groups like buys diapers and buys energy drinks at 3:00 a.m. And the points that don't fit into any group, spotting those is called anomaly detection, and it's one way your bank notices your card being used in a country you've never been to.

### Self-Supervised Learning

**12:42** · Then there's dimensionality reduction.

**12:45** · Principal component analysis, or PCA, finds the directions in which your data varies the most and squashes everything onto just those, so you can squash a thousand features into 50 or plot them in 2D while losing as little as possible. And there's a clever trick in between called self-supervised learning, where the data labels itself. For example, you hide a word in a sentence and make the model guess it. The answer is already right there in the data.

### Neural Networks Explained

**13:09** · Remember that one. It's going to be very important later. All of these algorithms are great, but they share one big problem. They're only as good as the features you give them. For a house, that's easy, but what are the features of a cat in a photo? Pixel number 4,086 is slightly orange? For decades, people hand crafted features like edge detectors, which is called feature engineering, and it was a pain. What we really want is a model that figures out its own features. Enter neural networks.

**13:39** · A neural network is made of artificial neurons, which are very loosely inspired by the brain. A neuron takes some inputs, multiplies each one by a weight, adds them up together with a bias, just like our line from before, and passes the result through an activation function.

**13:54** · That's it. A single neuron like this is called a perceptron, and it can only draw straight lines. The fix is to stack neurons into layers, an input layer, one or more hidden layers, and an output layer, where every neuron connects to every neuron in the next layer. When a network has lots of hidden layers, that's deep learning. But here's the catch. If every neuron just multiplies and adds, stacking 100 layers is mathematically the same as one single layer. It's just one big linear function wearing a trench coat.

### Backpropagation

**14:22** · That's why you need a non-linear activation function which bends things. The most famous one is ReLU. If the number is negative, make it zero. Otherwise, leave it alone. That's the whole thing. And yet, with enough neurons, a network like this can approximate pretty much any function, which is known as the universal approximation theorem. Running data through the network to get a prediction is called the forward pass.

**14:46** · To train it, you still use gradient descent, but now you need the gradient for millions of weights. This is where back propagation comes in. It starts at the loss and works backwards through the network using the chain rule from calculus to figure out how much each weight contributed to the error. Think of it as passing the blame backwards, layer by layer. Luckily, frameworks like PyTorch do this automatically, so you never have to do it by hand. Deep networks bring their own problems. As the gradient travels back through many layers, it gets multiplied again and again, so it can shrink to almost zero and the early layers stop learning.

### Vanishing Gradients & Regularization

**15:20** · That's the vanishing gradient, or it blows up instead, the exploding gradient. The fixes? Normalization layers which keep the numbers in a healthy range, and residual connections which let the signal skip over layers like a highway for gradients. That one trick made hundred-layer networks possible. And since big networks are scary good at overfitting, there's a whole toolbox against it called regularization. L1 and L2 regularization add a penalty for large weights, so the model prefers simple explanations.

### GPUs & the Deep Learning Boom

**15:49** · Dropout randomly switches off some neurons during training, so the network can't rely too much on any single one. It sounds stupid, but it works. And with early stopping, you watch the loss on the validation data, and the moment it starts going back up, you stop because that's your model starting to memorize. Oh yeah, remember when I said it's all matrix multiplication? I wasn't joking.

**16:09** · A whole layer of a neural network is really just one big matrix multiplication followed by that activation function. And there's a piece of hardware that's insanely good at millions of simple multiplications at the same time, the graphics card. A CPU has a few very smart cores, but a GPU has thousands of simpler ones that work in parallel, originally to calculate pixels for video games. In 2012, a neural network called AlexNet was trained on two gaming GPUs and crushed the competition at ImageNet, a huge image recognition challenge. That's when the deep learning boom took off.

### Convolutional Neural Networks (CNNs)

**16:39** · Big data plus fast GPUs plus better algorithms. But for images, regular neural networks have a problem. A 1,000 by 1,000 pixel photo is 3 million numbers. Connect each of them to just a 1,000 neurons and you need 3 billion weights for the first layer alone. Plus, a cat in the top left corner and the same cat in the bottom right look completely different to it. So instead, convolutional neural networks or CNNs take a tiny grid of weights called a filter, maybe 3 by 3, and slide it across the entire image.

**17:11** · At every position, it multiplies and adds up the pixels underneath and lights up when it finds the pattern it's looking for, like a vertical edge. Since the same filter is reused everywhere, the network can find a pattern no matter where it is with way fewer weights. Then pooling shrinks the result, for example, by keeping only the biggest value in every 2 by 2 block. Stack a bunch of these layers and something beautiful happens.

### Tokens & Embeddings

**17:35** · The first layers learn edges. The next ones combine them into textures and shapes, then eyes and ears, and finally, cat. Nobody told it to do that. It just figured it out. Okay, images are cool, but what about text? Remember, computers need numbers. So first, text gets chopped into small pieces called tokens. These can be whole words, but usually they're chunks of words. So unbelievable might become un, believe, and able.

**18:01** · Every token gets an ID from a fixed vocabulary, but these IDs are just labels. Token number 2,817 isn't anymore similar to 2,818 than to anything else. So every token is turned into an embedding, a long vector of numbers that the model learns during training where words with similar meanings end up close to each other, and directions in this space actually mean something. Take the vector for king, subtract man, add woman, and you land right next to queen. Meaning is just geometry. And it's not just words.

### RNNs

**18:32** · Recommendation systems like YouTube's turn you and every video into vectors like this and recommend the videos closest to your taste, which is probably how this video found you. But text is a sequence and order matters. Dog bites man is not man bites dog. Recurrent neural networks or RNNs read text one token at a time, carrying along a running summary of everything so far.

### Attention & Transformers

**18:56** · But it's a summary of a summary of a summary. So by the end of a long paragraph, the beginning has faded away.

**19:03** · Plus, every step has to wait for the one before it, so you can't compute them in parallel. And GPUs are only fast when they can do everything at once. In 2017, a group of researchers at Google published a paper with maybe the most confident title of all time. Attention is all you need. And they were kind of right. The idea behind attention is simple. Instead of passing a summary along, let every token look directly at every other token and decide which ones matter. Take this sentence.

**19:31** · The animal didn't cross the street because it was too tired. To understand what it means, the model has to pay attention to animal, not street. Here's how it works.

**19:42** · Every token creates three vectors. A query, what am I looking for? A key, what do I contain? And a value, what do I hand over if you pick me? Each query is compared with every key, which scores how relevant they are. A softmax turns these scores into weights and the token takes a weighted mix of all the values. So it's basically a fuzzy search.

**20:03** · Instead of one exact match, you get a little bit of everything mixed by relevance. Doing this several times in parallel, so every head can look for a different kind of relationship, is called multi-head attention. And since attention looks at all tokens at once, it has no idea what order they're in. So you add a positional encoding to every token, which is like stamping each word with seat number. Combine attention with a regular neural network, add residual connections and normalization, and you've got a transformer block. Stack a few dozen of those and you have a transformer.

**20:32** · The best part, since all tokens are processed at the same time, it's perfect for GPUs. The downside, since every token looks at every other token, doubling the length of the text means four times the work. Encoders like BERT read the whole text at once and are great at understanding it. Decoders like GPT can only look backwards and are great at generating text, one token after another. And that brings us to the thing everyone's talking about. A large language model, or LLM, is basically just a gigantic transformer trained to do one thing, predict the next token.

### Large Language Models (LLMs)

**21:07** · Give it the cat sat on the and it gives you a probability for every token in its vocabulary. Matt might get 40%, sofa 20%, and quantum accelerator hopefully close to zero. To train it, you take a giant pile of text from the internet, books, and code, hide the next word and make the model guess trillions of times.

**21:27** · Remember self-supervised learning? This is it. Nobody has to label anything because the text labels itself. This is called pre-training. And to get really good at predicting the next word, the model is forced to pick up grammar, facts about the world, and even some reasoning along the way. And it keeps getting better the bigger you make it. The loss drops in a surprisingly predictable way as you add more parameters, more data, and more compute.

**21:51** · These are called scaling laws, and they're why companies are now building data centers that use as much electricity as entire cities. To generate text, the model predicts one token, adds it to the input, and predicts the next one over and over.

**22:04** · Which token it picks is controlled by the temperature. At low temperature, it almost always picks the most likely one, which is safe but boring. And at high temperature, it takes more risks, which is creative until it isn't. How much text it can see at once is its context window, kind of like its short-term memory. And what you put in that window matters. Clear instructions, some context, and a couple of examples can make the same model way smarter. That's prompt engineering. But here's the thing. An LLM is trained to produce text that sounds plausible, not text that's true.

### Hallucinations & Fine-Tuning

**22:35** · So when it doesn't know something, it often doesn't say I don't know. It confidently makes something up. This is called a hallucination. A model fresh out of pre-training called a base model is just a really fancy autocomplete. Ask it what's the capital of France, and it might reply what's the capital of Germany? Because on the internet, questions like that tend to come in lists. To turn it into an assistant, you fine-tune it on a much smaller set of example conversations known as instruction tuning. But to make it great, you need something that learns by trial and error.

### Reinforcement Learning

**23:07** · That's reinforcement learning, the third big type of machine learning, and it's basically how you train a dog. There's an agent which takes actions in an environment. After every action, it lands in a new state and gets a reward, like a treat or a punishment. Nobody tells it the right move. It just tries stuff and slowly learns a policy, a strategy for which action to take in which situation to collect the most reward. The tricky part is the exploration versus exploitation tradeoff. Do you keep ordering your favorite pizza or try something new that might be even better?

**23:38** · Only exploit and you never discover anything new. Only explore and you never cash in on what you've learned. Combine this with deep neural networks and you get deep reinforcement learning, which learned to play Atari games just from the pixels on the screen. Later, it gave us AlphaGo, which beat the best players in the world at Go, a game with more possible positions than there are atoms in the universe. But RL agents are also scary good at finding loopholes.

**24:03** · In one famous experiment, an AI playing a boat racing game figured out it could score more points by driving in circles and hitting the same targets over and over instead of finishing the race. It kept crashing and catching on fire, but hey, the score was great. This is called reward hacking. For LLMs, this becomes RLHF, or reinforcement learning from human feedback. Humans pick the better of two answers, a reward model learns what humans prefer, and the LLM is trained to maximize that reward. And yes, it'll try to hack that too.

### RLHF & Reasoning Models

**24:35** · For example, by just telling people what they want to hear.

**24:39** · The same idea now teaches models to think. The model writes out a long chain of thought before answering. It gets rewarded when the final answer is correct, like a math problem that can be checked automatically. These are reasoning models, and more thinking time tends to make them smarter. Okay, LLMs generate text, but how do you generate an image? An early hit was GANs, or generative adversarial networks. Two networks, a counterfeiter making fake images and a cop trying to catch them, pushing each other until the fakes look real.

### GANs & Diffusion Models

**25:08** · But today, most image generators are diffusion models, and the idea is kind of genius. Take a real image and add a tiny bit of random noise, then a bit more, and more until it's pure static. Then train a neural network to do the reverse. Look at a noisy image and predict the noise so you can remove it. Once it's trained, you start from pure noise and denoise it step by step until an image appears. To control what appears, every step is guided by an embedding of your text prompt. That's how an astronaut riding a horse on Mars turns into an actual picture.

### AI Voice & Multimodal Models

**25:40** · And it's not just images. Remember how sound is just a long list of numbers? Like really long. 1 second of CD quality audio is 44,100 of them. So modern speech models first compress audio into a short sequence of audio tokens, like a tokenizer but for sound. Then you do exactly what you do with text. A transformer predicts the next audio token given the text you wanted to say, and those tokens get decoded back into speech. That's the idea behind those voice demos from earlier. And the biggest models now do all of this at once.

**26:11** · Text, images, and audio all become tokens in one model.

### Quantization, Distillation & LoRA

**26:16** · These are called multimodal models, which is why you can show a chatbot a photo of your fridge and ask what to cook. Remember inference? For big models, that's where a ton of the money goes. A model with 70 billion parameters stored as 16-bit numbers needs 140 gigabytes of memory just to load. So people use quantization, storing every weight with fewer bits like eight or even four, which makes the model way smaller and faster and only a little bit dumber.

**26:45** · Or distillation where a big teacher model trains a small student model to imitate it. And to teach a model something new, you don't have to retrain all its billions of weights. LoRA freezes the original model and trains a tiny set of extra weights on the side, often less than 1% of the original. But a model only knows what was in its training data. To ask it about your company's documents, you use RAG or retrieval augmented generation.

### RAG & AI Agents

**27:10** · Turn all your documents into embeddings and store them in a vector database. When someone asks a question, find the most similar chunks and paste them right into the prompt. It's an open book exam for AI. Finally, given LLM tools like web search, a code interpreter, or an API, and let it decide on its own which one to use step by step in a loop until the job is done and you've got an AI agent.

### Outro

**27:33** · That was machine learning in a nutshell. Hope you liked it. And if you want to hear an AI voice that performs instead of just reading, try Drama 3 from Fish Audio. 80% off the API through November 30th. Links in the description and the pinned comment.