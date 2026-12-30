# PDF Q&A on AWS Bedrock

Ask a question about a PDF and get an answer drawn from its text. This is a small retrieval-augmented generation (RAG) app with a Streamlit interface.

![App screenshot](https://github.com/user-attachments/assets/b778eefb-c76a-4240-9092-5588c399bf98)

## How it works

1. **Split:** the PDF is loaded and cut into overlapping chunks.
2. **Embed:** Amazon Titan turns each chunk into a vector, stored in a FAISS index.
3. **Retrieve:** the three chunks closest to the question are pulled from the index.
4. **Answer:** a model on AWS Bedrock answers from those chunks, and is told to say so when it doesn't know.

The app can answer with AI21 Jurassic-2 or Llama 3 8B. The buttons still carry the older labels "Claude Output" and "Llama2 Output".

## Run it

You need an AWS account with access to these Bedrock models, and AWS credentials set up on your machine.

```bash
git clone https://github.com/nxveenx/aws-bedrock-pdf-qa.git
cd aws-bedrock-pdf-qa/AWS_bedrock_QA
pip install -r requirements.txt langchain-community
aws configure
streamlit run app.py
```

Set `file_path` in `app.py` to your own PDF, then click **Vectors Update** in the sidebar before asking a question.

**Tools:** Python, AWS Bedrock, LangChain, FAISS, Streamlit
