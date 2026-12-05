# What is model landscape?
- The model landscape refers to the different types of ai models available, how they are developed and distributed and differnce ways the devs can access and deploy them.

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
1. Small models which are tsined on lesser data and have less weights params.
2. Larage model which are trained on large amount of data and ahve large number of weights params
