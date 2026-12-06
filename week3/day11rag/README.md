RAG - Retrieval Augmented Generation

Retrieval - When a user asks a question, the system embeds the query and finds the most relevant stored chunks. (the information from knowledgebase)
Augmentation Generation - The retrieved snippets are added to the prompt and sent to the LLM to write a grounded answer

How It Works

    - Prepare the knowledge base: Documents or data are split into chunks, turned into numerical representations (embeddings), and stored in a database.
    - Retrieve relevant info: When a user asks a question, the system searches the stored data for the closest matches.
    - Augment the prompt: Those matching snippets are bundled with the user's question and handed to the AI model.
    - Generate the response: The AI writes an answer grounded in the retrieved details.

usage-

    - Fewer hallucinations: Grounding answers in source material reduces made-up or off-base replies
    - Fresh & private data: Models can use internal company docs, recent updates, or specialized records without retraining. (You can connect an AI to recent information or internal company files without retraining the model.)
    - Source traceability: Systems can point back to the exact documents or passages used to form an answer. ( Because the system pulls from specific documents, it's easier to trace where an answer came from.)
    - Lower update costs: Refreshing a knowledge base is much cheaper and faster than retraining an LLM.

Common UseCases:

    - Customer support bots: Answering questions using up-to-date help centers, manuals, and policy docs.
    - Internal knowledge assistants: Helping employees search company wikis, SOPs, and project notes.
    - Domain research & analysis: Querying legal filings, medical literature, or coding tutorials with source context.

due to rigid system-matching exact keyword and return the information from knowledge base accordingly.
So next things are optimized it and/or solve those problem
