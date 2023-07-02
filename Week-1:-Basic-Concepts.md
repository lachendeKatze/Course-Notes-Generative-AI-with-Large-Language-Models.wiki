# Week 1: Generative AI use cases, project lifecycle, and model pre-training

## Learning Objectives:

* Discuss model pre-training and the value of continued pre-training vs fine-tuning
* Define the terms Generative AI, large language models, prompt, and describe the transformer architecture that powers LLMs
* Describe the steps in a typical LLM-based, generative AI model lifecycle and discuss the constraining factors that drive decisions at each step of model lifecycle
* Discuss computational challenges during model pre-training and determine how to efficiently reduce memory footprint
* Define the term scaling law and describe the laws that have been discovered for LLMs related to training dataset size, compute budget, inference requirements, and other factors.

### Notes:

**Keyword/Concept: Generative AI**

Definition: Generative AI is a branch of artificial intelligence that focuses on modeling and generating new data based on learned patterns from existing data. It involves the use of machine learning algorithms and models to create original content that resembles or extends the training data. Generative AI aims to understand and mimic the underlying distribution of the data to generate new samples.

Explanation:
Generative AI models, such as generative adversarial networks (GANs) and variational autoencoders (VAEs), learn the complex relationships and structures within the training data to generate new instances that resemble the original data. These models capture the underlying patterns and statistical characteristics of the data and can be used to create diverse outputs, such as images, text, audio, and more.

For example, in image generation, generative AI can be employed to create realistic images of faces, landscapes, or even non-existent objects. In natural language processing, generative AI can generate coherent and contextually relevant text, enabling applications like automated story generation or chatbot responses.

The primary goal of generative AI is to create new and original content by modeling the probability distribution of the training data. It allows for creative exploration and can generate novel samples beyond what exists in the original dataset. However, generating high-quality and coherent outputs remains a challenge, and human evaluation and fine-tuning are often necessary to ensure the generated content meets the desired criteria.

Questions:
1) What is the main objective of generative AI?
2) What are some popular techniques or models used in generative AI?
3) Can you provide an example of a real-world application where generative AI is utilized?

**Keyword/Concept: Discriminative AI**

Definition: Discriminative AI refers to a branch of artificial intelligence that focuses on classification or discrimination tasks. It involves building models that can distinguish and classify data into different predefined categories based on the learned patterns and features. Discriminative AI aims to learn the decision boundaries between different classes of data.

Explanation:
Discriminative AI models are designed to learn the relationship between input data and their corresponding labels or categories. These models focus on capturing the distinctive features that separate different classes or categories. Unlike generative models that model the underlying data distribution, discriminative models focus on learning the decision boundaries or decision functions that can accurately classify new unseen instances.

For example, in image classification, discriminative AI models, such as convolutional neural networks (CNNs), are trained on labeled images to accurately classify them into predefined categories, such as identifying whether an image contains a cat or a dog. In sentiment analysis, discriminative AI models can determine the sentiment expressed in a text, such as classifying a movie review as positive or negative.

The primary goal of discriminative AI is to make accurate predictions or classifications based on the learned patterns and features. These models typically do not generate new data but focus on learning the discriminative characteristics that separate different classes. Discriminative AI has been widely applied in various domains, including healthcare diagnosis, fraud detection, spam filtering, and many more.

Questions:
1) What is the main focus of discriminative AI and how does it differ from generative AI?
2) What are some common algorithms or models used in discriminative AI?
3) Can you provide an example of a real-world application where discriminative AI is utilized?

