# AI Data Analysis CoPilot

## Background 
This is an AI assissted data analysis Copilot that helps users dive into a dataset quicker and learn about its important features and values quickly. It can provide a short summary of the values and basic level stats as well as provide different visualizations and models that would be beneficial for that dataset. It allows the user to chat with the bot and ask questions regarding specific datasets or regarding data science or data analysis. The purpose of this tool is to assist in faster data analysis turnouts and bring more effiecnency and reasoning based work. 

## Features 
The main features of this AI agent are the ability to utilize it as a normal chatbot in the field of data analysis, as well as the ability to ask questions regarding a specific dataset that a user may be interested in. In the backround of the agent, there are 2 other engine tools that help in recognizing the users needs, a recommender and a profiler. The profiler creats a profile out of the uploaded dataset that makes the data readable by the AI, so that it can make recommendations off of it. It reads its categorical and numerical data and looks at all the features involved in the dataest. The recommender gives usefull knoweldge and statistical visualization based on the profile made for what would be most usefull for the user based on the prompt entered. These two features allow for in depth analysis to be done according to the user needs and wants. 

## Paths 
Path to source code directory (``cd src``)
Path to test directory(``cd tests``)
Path to the requirment specification and design document is in the root of the proejct folder and can be found in the file called (``requirement_specification.md``)

## Architecture / Project Structure 
The entire project starts from first the Presentation Layer, which is located in src/iterface/cli.py and leads into the Engine process and message handling. The next step involved is the Engine layer which starts at src/engine/engine.py and generates the profile, classifies the intent and handles the users message. From these it uses gemein_client.py and profiler.py to build the dataset profile and generate the the json and response text. It then goes onto the Intent dispatcher in the Engine layer, which looks at the intent of the prompt and runs either suggest_eda(), suggest_models(), or suggest_insights(). Once the intent and suggest function is built and picked, the Engine sends the request to the gemini AI used in this project. Once the response is collected, it is saved as a conversation in google sheets. In the sessions tab, it track the new session started, and in the messages, it tracks each message sent and recieved by the chatbot in that sessions. This is the Storgae Layer handeled by src.storage.storage_handler.py. If the session is ended, and restarted, a new session ID will be made and another row will track that session and messages within it. Once this is complete, the response of the AI is shown on the terminal for the user to read and further go off of. 



## Installation 
1. To begin with, dowload the project folder to your local device or you can clone this repositiory into your workspace. Then is your IDE (recommened VS code) of choice, you must create a virtual enviorment first. So run (``python -m venv .venv``) (``source .venv/bin/activate``)
2. The installation required to run this agent are all listed within requirements.txt. With the virtual envirment activated, run (``pip install -r requirements.txt``). This installs pandas, numpy, google-genai, python-dotenv, gspread, and oauth2client. 
3. You will need to configure your own Gemini API key for the gemeini model you will be using and also get google sheets credentials. The (``.env.example``) is provided, which will need to be renamed to (``.env``) for where you can add the Gemini API key and the Google Spreadsheets name (recommended data-analysis-copilot) because that is used in the code, but can changed in storage_handler.py. When creating the folder for google spreadsheets credentials, copy the credential info and paste it into the (``service_account.example.json``) file in the project folder, which you will need to rename to (``service_account.json``) . Share the googlesheets spreadsheet with the email given from the credential and turn on editor mode. 
4. The dataset folder already has some example datasets to use, but before prompting, add any datasests you want to use in their before running the program. 
5. Run a quick check on which version of python you have with (``python --version``), to see whether python or python3 works on your terminal. 


## Running Application 
Once all the above steps are completed, you run the program with (``python3 -m src.interface.cli``) and follow the prompts shown on the terminal. And press quit or exit when you want to end the session. 


## Running Tests
To run all the checks and test on the agent's program, you can run them through their folder gorups. From the project root, run (``pytest tests/storage/test_storage.py``) to run the storage layer tests. To run the Interface layer tests, run (``pytest tests/interface/test_interface.py``). And to run the engine layer and the helping files, run (``pytest tests/engine/ -v``)


## Demo Video
This is the link to the demo video on the complete start up of integrating this agent into your own enviorment: 
(Link to the video here)


