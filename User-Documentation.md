## User Documentation for RTDIP-SDK Pipeline Configuration Assistant

### Overview

Welcome to the RTDIP-SDK Pipeline Configuration Assistant. This tool leverages a Language Model (GPT 3.5-turbo) connected to a content hub that contains a variety of RTDIP-SDK pipeline configurations. Through the use of Retrieval Augmented Generation (RAG), the assistant can understand your input queries and provide relevant pipeline configuration suggestions.

### Getting Started

#### Prerequisites

Before you begin, ensure that you have:

- Python version 3.11 or higher
- An OpenAI Access Token
- Docker Desktop

---

### Accessing the Assistant

To begin using the RTDIP-SDK Pipeline Configuration Assistant, you'll first need to set it up on your system. Detailed instructions for building and deploying the assistant can be found in our [Building and Deploying Documentation](https://github.com/amosproj/amos2023ws05-pipeline-config-chat-ai/wiki/Build-and-Deploy-Steps). This guide will walk you through the necessary steps to get the assistant up and running.

Once you have successfully deployed the assistant, you can access it through the provided URL. 

### Using the Assistant

#### Submitting Queries

1. **Input Query**: In the provided input field, type your query related to RTDIP-SDK pipeline configurations. For example, 
"I would like to use RTDIP components to read from SparkDeltaSource, transform using PandasToPySparkTransformer, then write to SparkEventhubDestination , return Python code ."
2. **Submit Query**: Press the 'Enter' key  to send your query to the assistant.

#### Receiving Answers

 After submitting your query, the assistant will process it and display a suggested pipeline configuration or related information.

Example :

<img width="500" alt="Screenshot 2024-01-31 at 11 03 19" src="https://github.com/amosproj/amos2023ws05-pipeline-config-chat-ai/assets/62404292/0f143cac-9098-495a-a035-582810b502c8">

#### Interacting with Content Store

- The assistant is connected to a content store that contains the examples of various RTDIP-SDK pipeline configurations.
- You can ask for specific examples or templates, and the assistant will retrieve relevant content from the hub.


#### Updating Content Store

The "Update Content Store" button is designed to synchronize your local content store with the latest updates from the 'core' of the RTDIP repository. When new sources, transformers, or destinations are committed to the repository, clicking this button will trigger the script to selectively check out these updates and apply them to your local content store. The script initializes a local repository, configures it for sparse checkout, pulls the specific content from the remote repository, and then copies it over to the designated local directory, ensuring that your local store is up-to-date with the remote repository's latest developments.

<img width="500" alt="Screenshot 2024-02-03 022217" src="https://github.com/amosproj/amos2023ws05-pipeline-config-chat-ai/assets/62404292/060bbfa4-dbec-4268-af3d-d293218ba00d">



### Best Practices for Querying

- Be specific in your queries to receive the most accurate suggestions.
- Use relevant keywords related to the RTDIP-SDK pipeline configurations.
- If you specify a source, transformer, or destination that is not present in the content store, the output will still be correct. However, it will include the message 'Specify the required arguments and methods for the transformer' to prompt the user for additional input.

<img width="500" alt="Screenshot 2024-02-03 020550" src="https://github.com/amosproj/amos2023ws05-pipeline-config-chat-ai/assets/62404292/6cd66eb2-17dd-4ebc-aa94-1e12b40910c7">


### Troubleshooting

- **No Response**: If you do not receive any response, verify your internet connection and try resubmitting your query.
- **Unclear Responses**: If the assistant's response is not clear, try rephrasing your query with more specific explanations.



### FAQ

**Q: Is there a limit to the number of queries I can submit?**  
A: No, you can submit as many queries as you like.

**Q: What should I do if the assistant's suggestions don't fully meet my requirements?**
A: While the assistant aims to provide the most relevant suggestions based on your query, it might not always cover every specific requirement. In such cases, you can refine your query for more precision .