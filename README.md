# AI Web Summarizer

An AI-powered web application that summarizes webpage content into concise, easy-to-understand summaries using the OpenAI API. Simply provide a webpage URL, and the application extracts its content and generates a summarized version, saving you time when reading lengthy articles and web pages.

## Features

- **URL-Based Summarization:** Enter a webpage URL to generate its summary.
- **Web Scraping:** Extracts webpage content using BeautifulSoup4.
- **AI-Powered Summaries:** Uses the OpenAI API to generate meaningful and concise summaries.
- **Interactive Interface:** Simple and user-friendly web interface built with Gradio.
- **Time Saving:** Quickly understand lengthy articles without reading the entire webpage.

## Tech Stack

- **Language:** Python
- **LLM Integration:** OpenAI API
- **Web Scraping:** BeautifulSoup4
- **Frontend / UI:** Gradio
- **Environment Management:** Python dotenv

## Project Structure

```text
WebSummariser/
│
├── summarizer.py       # Main application logic
├── app.py       # Main application logic
├── requirements.txt    # Project dependencies
├── .env                # Environment variables (not committed)
├── .gitignore          # Git ignored files
└── README.md           # Project documentation
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory and add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key
```

Never commit your `.env` file or expose your API key publicly.

### 5. Run the Application

```bash
python app.py
```

Once the application starts, open the local Gradio URL displayed in your terminal to access the web interface.

## How It Works

1. The user enters a webpage URL.
2. BeautifulSoup4 extracts the relevant textual content from the webpage.
3. The extracted content is passed to the OpenAI API.
4. The LLM processes the content and generates a concise summary.
5. Gradio displays the generated summary through an interactive interface.

## Future Improvements

- Support summarization of PDF documents.
- Add multiple summarization styles (bullet points, detailed, and short).
- Implement text chunking for handling lengthy webpages.
- Add support for multiple LLM providers.
- Deploy the application to a cloud platform.

## License

This project is open-source and available under the MIT License.