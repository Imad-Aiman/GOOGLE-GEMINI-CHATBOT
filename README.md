<H1>Google Gemini AI Chatbot</H1>
A conversational AI chatbot built using Python, Streamlit, and the Google Gemini Pro API. The application provides an interactive chat interface where users can enter prompts and receive AI-generated responses from Google's Gemini model.

Project Overview
This project demonstrates how to integrate Google's Generative AI API into a simple web application using Streamlit.

The chatbot:

Accepts messages through a Streamlit chat input.
Sends user prompts to the Gemini Pro model.
Displays AI-generated responses in a chat-style interface.
Maintains the conversation history during the active Streamlit session.
Technologies Used
Python – Application programming language
Streamlit – Interactive web application and chat interface
Google Generative AI SDK – Connects the application to Google's Gemini API
Gemini Pro – Generative AI model used to produce responses
python-dotenv – Loads the API key from environment variables
Project Structure
GOOGLE-GEMINI-CHATBOT/
│
├── main.py
├── requirements.txt
├── .env                 # Create locally; do not commit API keys
└── README.md

The uploaded project archive also contains a local virtual environment and a Streamlit configuration file. A virtual environment should be created on each machine rather than committed to GitHub.

Prerequisites
Before running the application, make sure you have:

Python installed (Python 3.8 or later is recommended).
A Google AI Studio API key with access to the Gemini model used by the application.
Internet connectivity to communicate with the Gemini API.
Installation and Setup
1. Clone the repository
git clone https://github.com/Imad-Aiman/GOOGLE-GEMINI-CHATBOT
cd GOOGLE-GEMINI-CHATBOT
If this project is stored in a separate repository, replace the URL and directory name with your repository details.

2. Create a virtual environment
python -m venv venv
Activate it:

Windows (Command Prompt):

venv\Scripts\activate
macOS / Linux:

source venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
The project's requirements.txt specifies:

streamlit==1.30.0
google-generativeai==0.3.2
python-dotenv==1.0.1
4. Get your Google Gemini API key
Visit Google AI Studio.
Sign in with your Google account.
Create or obtain an API key.
Keep the key private.
5. Configure the environment variable
Create a file named .env in the same directory as main.py and add:

GOOGLE_API_KEY=your_google_gemini_api_key
Replace the example value with your actual API key.

Security: Never upload your real .env file or expose your API key in source code, screenshots, or public repositories. Add .env and your virtual environment directory to .gitignore.

Example .gitignore:

.env
venv/
__pycache__/
*.py[cod]
6. Run the chatbot
From the project directory, execute:

streamlit run main.py
Streamlit will start the application and provide a local URL (usually http://localhost:8501) that you can open in your browser.

How It Works
The application loads the environment variables using python-dotenv.
It reads the GOOGLE_API_KEY value and configures the Google Generative AI SDK.
It initializes the Gemini Pro model and starts a chat session.
Streamlit displays previous messages from the active chat session.
When a user submits a prompt, the application sends it to Gemini.
The generated response is displayed in the chat interface.
Main Components
Component	Purpose
main.py	Contains the Streamlit interface and Gemini chat integration
requirements.txt	Lists the Python package dependencies
.env	Stores the Google API key locally
streamlit configuration	Contains Streamlit server and application settings
Future Enhancements
Add a button to clear or restart the conversation.
Support multiple chat sessions.
Add error handling for missing or invalid API keys and API failures.
Add a configurable model selector.
Improve the interface with custom styling and chat controls.
Add deployment instructions for Streamlit Community Cloud.
Important Notes
This project uses the gemini-pro model identifier as specified in the source code. Model availability and API support can change; check the Google AI documentation if the model is unavailable.
The conversation history is maintained in Streamlit's session state and is not stored in a permanent database.
The repository's uploaded .env file contains a placeholder. Create your own local .env file with a valid API key before running the application.
Do not commit the venv/ directory. It contains machine-specific installed packages and is not required in the GitHub repository.
Project: Google Gemini AI Chatbot
Interface: Streamlit
AI Model: Gemini Pro

Author
Imad Aiman

GitHub: Imad-Aiman


