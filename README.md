# RunAI API Call with LangChain

This project demonstrates how to authenticate with the RunAI API and use it as a backend for LangChain's `ChatOpenAI` interface.

## Features

- **Automated Token Management**: Handles the OAuth2 client credentials flow to obtain a short-lived access token (15-minute validity).
- **LangChain Integration**: Seamlessly connects RunAI's GLM models to LangChain's ecosystem.
- **Support for GLM-4.5-Air**: Configured to work with the `zai-org/GLM-4.5-Air` model hosted on RunAI.

## Prerequisites

- [Python 3.9+](https://www.python.org/)
- RunAI Client Credentials (`CLIENT_ID` and `CLIENT_SECRET`).
- Access to the RunAI API endpoints.

## Installation

Install the required dependencies using pip:

```bash
pip install langchain-openai requests
```

## Configuration

Update the following variables in your script or notebook:

```python
CLIENT_ID = "your-client-id"
CLIENT_SECRET = "your-client-secret"
MODEL_NAME = "zai-org/GLM-4.5-Air"
TOKEN_URL = "https://runai.sns.com.my/api/v1/token"
API_ENDPOINT = "https://runai.sns.com.my/v9"
```

## Usage

### 1. Obtain Access Token
The RunAI API uses a client credentials flow. Tokens are typically valid for 15 minutes.

```python
import requests

token_payload = {
    "grantType": 'client_credentials',
    'clientId': CLIENT_ID,
    'clientSecret': CLIENT_SECRET
}
api_token = requests.post(TOKEN_URL, json=token_payload).json().get('accessToken')
```

### 2. Initialize LangChain
Use the `ChatOpenAI` class with the custom `base_url` and `api_key` (the obtained token).

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model=MODEL_NAME,
    api_key=api_token,
    base_url=API_ENDPOINT,
)
```

### 3. Invoke the Model
```python
messages = [
    ("system", "You are a helpful assistant."),
    ("human", "I love programming."),
]
response = llm.invoke(messages)
print(response.content)
```

## Project Structure

- `main.ipynb`: A Jupyter notebook containing the complete implementation and testing cells.
- `README.md`: Project documentation.
