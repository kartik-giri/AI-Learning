# What are LLM capabilities and failure modes?
- LLM Capabilities -> The LLM capabilities are the tasks or types of problem which LLM can solve effectively.

- Failure Modes - The failure modes of LLM are the task or situation where LLM generate incorrect, unreliabe, inconsistent or misleading responses.


# Core LLM capabilities.

1. Language understanding and generation: 
- The LLm can understand the given context and generate response accordingly.
- This is possible because during training, the model learns statistical patterns and relationships between tokens, words, phrases and concepts.

2. Summarization:
- The LLM can summarize the long given text and produce the shorter vesrion containing the important points.
- Extractive: selects important existing sentences.
- Abstractive: generates a shorter explanation in its own words.

3. Information extraction:
- The LLM can extract the specific information unstructured text and convert it into structured data.
- For example, suppose a user provides:
- My name is John. I am 25 years old and work as a software engineer.
- You can ask an LLM to extract the information into JSON:
{
  "name": "John",
  "age": 25,
  "profession": "Software Engineer"
}

4. Classification:
- Classification means assigning input data to predefined categories.
- You are building an AI customer support system.
- A user sends:
- I cannot log into my account.
- The LLM classifies the message as:
{
  "category": "account_access",
  "priority": "medium"
}

5. Code generation:
- LLM is now capable to generate, explain, debug and modify code.

6. Reasoning and problem-solving:
- The LLM can solve problem that require multiple connexted steps.
- For example:
- A service receives 1,000 requests per second. Each request takes 100 ms. Estimate the average number of concurrent requests.
- The model needs to identify the relationship:
- Concurrent request
- Concurrency = Throughput * times Latency
= 1000 \times 0.1 = 100

7. Tools use
- The LLM can use external tools.
- An LLM can be integrated with external tools to perform actions and retrieve information.
- This is bedrock of building ai agents.

8. Semantic understanding:
- LLMs can identify meaning and relationships in language, even when different words express similar ideas.
- For example:
- "I want to purchase a laptop."
- "I'm looking to buy a computer."

9. Brainstorming and few-shot adaptation:
- Brainstorming: LLMs can generate ideas, alternatives, approaches and creative content.
- Few-shot adaptation: An LLM can adapt its output behavior based on a small number of examples provided directly in the prompt.

For example, imagine you want to convert customer messages into a particular JSON format.

Instead of only giving instructions, you provide examples:
Example 1:
Input: I want to cancel my subscription.
Output: {"intent": "cancellation"}

# Common LLM failure modes
1. Halluciation:
- Halluciation is the situation when LLM generates the convincing response but is factually wrong.
- It happens because LLM learns it apptern by predicting the next token and it uses those learn patterns to predcit the next token in inference.
- An LLM is trained to predict the next likely token based on the previous context.
- Its fundamental training objective is not to independently verify whether every statement it generates is factually true. 

# How do AI Engineers mitigate hallucinations?
- Technique	How it helps
- RAG	Retrieves relevant documents and provides them as context.
- Tool calling	Gets information from external systems or APIs.
- Citations	Makes answers traceable to their supporting sources.
- Validation	Checks outputs against schemas, rules or known facts.
- Human review	Allows important outputs to be checked by a person.
- sAbstention	Allows the model to say it doesn't have enough information.


2. Arithmetic mistakes:
- LLMs can make mathematical mistakes, particularly with exact calculations, large numbers and multi-step arithmetic.
- Remember that an LLM generates tokens autoregressively. It isn't inherently executing a conventional arithmetic algorithm every time it produces a numerical answer.

3. Brittle reasoning:
- Brittle reasoning means the model's reasoning or problem-solving performance can break when a problem is slightly changed, presented differently or given additional constraints.

4. Instruction-following failures:
- An LLM can sometimes fail to follow instructions precisely.
- Example:
- You ask:
- Return ONLY valid JSON.
- Do not include explanations.
{
  "name": "John",
  "age": 25
}

- But the model responds:
- Here is the requested JSON:
{
  "name": "John",
  "age": 25
}
- The JSON itself is valid, but the complete response violates your instruction to return only JSON.

# Engineering solution:
- For important output constraints, don't depend exclusively on natural-language instructions.
Use:
- Structured output / JSON schema.
- Programmatic validation.
- Retry or repair logic.
- Tests for instruction compliance.

5. Prompt sensitivity
- Prompt sensitivity means that small changes in the wording, structure or presentation of a prompt can sometimes produce significantly different model responses.

6. Context-related failures:
- An LLM can fail because the required information is missing, truncated, buried in a long context or not effectively used.

7. Outdated knowledge:
- An LLM's training knowledge is limited by the data and training process used to build that model.
- Use web search, APIs, databases or RAG to provide current information.

8. Nondeterminism:
- Nondeterminism means that an LLM can produce different outputs for the same input across multiple generations.
- The model produces a probability distribution over possible next tokens. Sampling parameters such as temperature and top-p influence how tokens are selected.

# How to think like an AI Engineer: Can it vs How reliably?
- The goal should not can AI does this task but how reliably it can do this particular task.


# Matching capabilities with engineering safeguards
- Here's a practical reference table.
- LLM task	           Potential failure	      Engineering safeguard
- Summarization	       Missing important detail.  Compare against source
-  Information extraction	Incorrect fields	Schema validation
- Classification	Wrong category	Evaluation dataset
- Arithmetic	Incorrect calculation	Calculator/code
- Reasoning	Logical mistakes	Tests and verification
- Question answering	Hallucination	RAG and citations
- Coding	Bugs and vulnerabilities	Tests and code review
- Current information	Outdated knowledge	APIs and web retrieval
- Instruction following	Incorrect format	Structured outputs
- Long documents	Missing relevant information	Retrieval and context selection

# We don't solve every LLM failure by writing a better prompt. Sometimes we need to add deterministic software, external tools, retrieval or validation. This is a fundamental mindset for AI engineering.


# Practical example: Building a reliable AI customer support system
1. User question
Where is order #12345?

2. LLM
Understands the intent and identifies the order ID.

3. Tool calling
Calls the order-status API.


4. Database
Returns the actual order status and estimated delivery date.


5. LLM
Converts the retrieved information into a natural-language response.


6. User receives the answer
Your order is in transit and is expected to arrive on December 5.


- This architecture uses the LLM for what it does well (understanding language and generating responses) and deterministic software for what it does well (retrieving actual order information).