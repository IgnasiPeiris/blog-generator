# Blog Generator 📝

A simple Python application that uses OpenAI's GPT-3.5-turbo-instruct model to generate blog paragraphs on any topic.

## Features

- Interactive command-line interface
- Generate paragraphs on any topic using OpenAI's API
- Continuous writing session support
- Environment variable configuration for API keys

## Requirements

- Python 3.x
- OpenAI API key
- Required packages:
  - openai
  - python-dotenv

## Setup

1. Install the required packages:
   ```bash
   pip install openai python-dotenv
   ```

2. Create a `.env` file in the project directory and add your OpenAI API key:
   ```
   API_KEY=your_openai_api_key_here
   ```

3. Run the application:
   ```bash
   python blog_generator.py
   ```

## Usage

1. Run the script
2. Type 'Y' when prompted to write a paragraph
3. Enter the topic you want the paragraph to be about
4. The AI will generate and display the paragraph
5. Continue writing more paragraphs or exit by typing anything other than 'Y'

## Note

Make sure to keep your `.env` file secure and never commit it to version control as it contains your API key.
