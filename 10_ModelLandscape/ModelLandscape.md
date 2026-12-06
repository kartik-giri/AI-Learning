# What is model landscape?
- The model landscape refers to the different types of ai models available, how they are developed and distributed and differENT ways the devs can access and deploy them.

# Closed/API models vs Open weight models.
1. The closed/Api models are the ai models which model wights are not publiciy available for devs to dwnload or independently host.
1. Create an account with the provider.
2. Obtain an API key.
3. Send your prompt to the provider's API.
4. The provider runs the model on its infrastructure.
5. You receive the generated response.
- Vendor lock-in means your application becomes heavily dependent on a particular provider, making it difficult or expensive to migrate to another provider.

2. Open weight models: These ai models are the models whose wieghts are publicly available for dev to download and deply them on there GPUS.
1. Download its model weights.
2. Set up a machine with suitable GPU resources.
3. Install an inference engine such as vLLM or Ollama.
4. Load the model into memory.
5. Send prompts to your own model-serving endpoint.

# Open-weight does not necessarily mean open-source.
- Why?
- Because making model weights available doesn't necessarily mean the developer has released:
- The complete training dataset.
- All training code.
- The complete training process.
- Unrestricted rights to use or redistribute the model


# Managed platforms and hosted open weights
1. Managed platforms allows devs to access and deploy the ai models through cloud infra managed by cloud provider.
- Examples:
- AWS Bedrock
- Google Vertex AI
- Azure AI Foundry
- These platforms can provide access to both proprietary models and open-weight models.

2. Hosted open-weight inference providers
- The platform which allows user to host ai models to deploy on there infra and mananges the infernce
- They can run open-weight models on their own infrastructure and expose an API that your application calls.


# A. Small models vs Large models
1. Small models which are tained on lesser data and have less weights params.
2. Larage model which are trained on large amount of data and ahve large number of weights params
- For example:
- 3B = 3 billion parameters.
- 8B = 8 billion parameters.
- 70B = 70 billion parameters.

# A smaller model specifically trained for a task might outperform a much larger general-purpose model on that task.


# Dense Model vs Mixture of experts.
1. The dense model is the neural network in which all the params participate in the computation of each input token.
- A dense model uses essentially all of its model parameters during the forward computation for each token.

# Forward pass
Forward computation (also called a forward pass) means passing input data through a neural network, layer by layer, to calculate its output.

- In an LLM, imagine the token "Hello":
1. Embedding layer: Converts the token ID into an embedding vector.
2. Self-attention: Processes the representation using information from other tokens.
3. FFN: Transforms the contextual representation using learned weights.
4. Output layer: Produces logits used to predict the next token.

2. The MOE is the neural network in which only the selected subset of expert parameters participate in the computation of each input token.
- In MOE the router routes the token to the experts which it thinks  suits the token most.
- The experts and router is inside the feed forwrd network.

- The forword feed network is the layer which refine the contextual representation of the token.
- Self-attention allows a token to gather information from other relevant tokens.
- The FFN transforms the resulting contextual representation through learned weights.
- This helps the model build richer representations.


# Total vs Active Parameters
- Total parameters 100 B. 
- All parameters across the model

- Active parameters 10 B.
Approximately activated per token

- The entire model contains 100 billion parameters.
- The router selects experts for each token.
- Approximately 10 billion parameters participate in the token's computation.


# General-purpose vs Specialized models
1. General purpose ai models are the ai models which are trained for wide range of task like chatgpt, claude etc.
2. Specialized models are the ai models which are trained for specific task like text to speech or speech to text.

# Reasoning vs Non-reasoning models
1. The reasoning models are the LLM which spends extra computation in infernce by creating the intermdiate reasoning tokens before creating the final respnse to solve the complex probelms.

2. Non-reasoning models -> These models doesnot spends extra computation in infernence before creating the whole response.

# Text-only vs Multimodal models
1. Text-only models: Primarily process and generate text.

2. Multimodal models: Can process or generate multiple types of information, such as:
- Text.
- Images.
- Audio.
- Video.

- A text-only model cannot directly interpret the image unless another system converts its contents into text or structured information first.


# Knowledge cutoff
- The knowledge cutoff means an exact date after which the training model stops. Means model is not trained on the data after a certain data.

- Model knowledge is encoded in learned weights.
- Context is information provided to the model during inference.
- External memory is information retrieved from outside the model.

- We can solve ait by giving context using RAG.


# Model version:
- The model version is the specific iteration or realte of a model.
- Different versions might have different:
- Capabilities.
- Latency.
- Pricing.
- Context windows.
- Tool-calling behavior.

# Model snapshot:
- The Model snapshot is the fixed , dated version of the model.
- Because it makes your application more predictable.
- The model version change doesn't change ai app response.

# Model depreciation
- It means the certain model or version is not supported or maintained by the provider after a certain date.

# What should an AI engineer do?
- Avoid blindly depending on moving model aliases for critical production workloads.
- Pin a model version when available.
- Monitor provider announcements.
- Test new model versions before switching.
- Maintain the ability to migrate to another model.
This is similar to dependency versioning in software engineering.


# Open-weight licensing
- We discussed that open-weight models let you download their weights.
- But can you automatically use any open-weight model commercially?
- No.
- This is where licensing becomes important.

# A model's license determines what you're legally allowed to do with it.

For example, a license may allow:
- Personal experimentation.
- Commercial applications.
- Modification.
- Redistribution.
But some licenses impose restrictions.

Some models may have:
- Permissive licenses.
- Restricted commercial-use terms.
- Acceptable-use requirements.
- Non-commercial restrictions.
Imagine you're building a paid AI SaaS product.

# You discover an excellent open-weight model.

Before integrating it into your product, you should check:
1. Does the license allow commercial use?
2. Are there restrictions on redistribution?
3. Are there usage restrictions?
4. Are there attribution requirements?
5. Are there additional conditions for your intended deployment?


# There is no universally best LLM
- This is the most important principle of the entire module.
- Imagine someone asks:
- "Which is the best LLM: GPT, Claude, Gemini, Llama, or Qwen?"
- There is no universally correct answer.
- Why?
- Because different models are optimized for different workloads.

For example:
Your requirement	What you might prioritize
Complex coding	Coding capability and reliability
Simple classification	Low cost and latency
Enterprise document processing	Privacy and context capacity
Voice assistant	Audio capabilities and latency
Self-hosted AI	Open weights and hardware requirements
Complex mathematical reasoning	Reasoning capabilities
Image understanding	Multimodal capabilities


# The model selection workflow
1. Define the task
   What exactly should the model do?
   Example: Analyze uploaded documents and extract important information.

2. Identify requirements   
   Do you need image support, reasoning, structured outputs, long context, or tool calling?

3. Shortlist models
   Find models that support your required capabilities.

4. Test on your own examples
   Run the same test cases through shortlisted models.

5. Measure quality 
   Which model produces the most accurate and reliable outputs?

6. Measure latency
   How long does each model take to respond?

7. Measure cost
   What does each model cost at your expected usage?

8. Inspect failures and choose  
   Identify failure patterns and select the model that best satisfies your requirements.

