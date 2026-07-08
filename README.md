
# Robinhood
Python script that could place an order to buy if morning and after-noon tasks to record price have completed.
Save API Token in .secets to connect

##
 * Look at todays 8 am price
 * Look at todays noon price
 * Lood at afterhours price 

###
I wanted to run an elevator pitch by you with a single page business plan for automating my Robinhood trading. The idea is to use a simple Python script that can automatically place a buy order based on certain conditions.	

###
test with secrets.dev and secrets.prod
	- secrets.dev is for development and testing
	- secrets.prod is for production
	API_KEY = "rh-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx="
	BASE64_PRIVATE_KEY = "xXXXXXXXXXXXXXXXXXXXXXXXXXXX="
	TEST = "false"


###
Sign up today.

Notes: Must have a Robinhood account.
		Must have Python installed on your machine.
			Must have pip installed to install dependencies.
				1. Clone the repo
				2. Create a virtual environment (optional but recommended)
				3. Install dependencies using `pip install -r requirements.txt`
				4. Create a `.secrets` file with your Robinhood API token in it.
				5. Run the script using `python robinhood.py`
                

##	Install Instructions 101

	GUI for Python3 implementation 

	Setup 
		env file
		your data
		your secrets
		your Docker env


##	Install Instructions .env 


#   pip install yfinance==1.4.1 pandas==3.0.3 numpy==1.24.0 scipy==1.10.0 matplotlib>=3.7.0 pyarrow>=12.0.0 lxml>=4.9.0

# ─────────────────────────────────────────────
# Development Environment Variables (Safe)
# Roku‑Book Project : Instructions pip install -- run once, then comment out of this file.
# ─────────────────────────────────────────────

# API keys (use test keys only)
ROBINHOOD_API_KEY_TEST=dev_test_key_here
BASE64_PRIVATE_KEY_TEST=dev_test_private_key_here

# App configuration
APP_ENV=development
DEBUG=true
LOG_LEVEL=info

# Local database (dev only)
DB_HOST=localhost
DB_PORT=5432
DB_USER=dev_user
DB_PASSWORD=dev_password
DB_NAME=dev_db

# Optional: service endpoints
API_BASE_URL=https://sandbox.api.example.com



##	In the .vscode folder add these files 
		config.json
		launch.json
		settings.json
		tasks.json

	{
    "name": "Robinhood Debug",
    "type": "debugpy",
    "request": "launch",
    "program": "${workspaceFolder}/screener.py",
    "console": "integratedTerminal",
    "python": "${workspaceFolder}/.venv/Scripts/python.exe"
}


##	launch.json

{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python Debugger: Current File",
            "type": "debugpy",
            "request": "launch",
            "program": "${workspaceFolder}/main.py",
            "console": "integratedTerminal"
        },
        {
            "name": "Python Debugger: Main.py",
            "type": "debugpy",
            "request": "launch",
            "program": "${workspaceFolder}/main.py",
            "console": "integratedTerminal",
            "python": "${workspaceFolder}/.venv/Scripts/python.exe"
        },
        {
            "name": "Robinhood Debug",
            "type": "debugpy",
            "request": "launch",
            "program": "${workspaceFolder}/screener.py",
            "console": "integratedTerminal",
            "python": "${workspaceFolder}/.venv/Scripts/python.exe"
        }
    ]
}


##	settings.json

{
    "python-envs.pythonProjects": [
        {
            "path": "main.py",
            "envManager": "ms-python.python:system",
            "packageManager": "ms-python.python:pip",
            "python.analysis.extraPaths": ["./src"]
        }
    ],
    "python-envs.defaultEnvManager": "ms-python.python:venv",
    "python-envs.workspaceSearchPaths": [
        ".venv",
        "*/.venv",
        ""
    ]
}


##	tasks.json

{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build-dev"
    }
]
}