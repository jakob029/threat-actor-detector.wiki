# General setup instructions
Each of the following system components are required for a fully working version of the project.

It is recommended to use a similar network setup to the one outlined under the network tab. However, that is optional if another setup is preferred.

It is assumed that each component is configured on a Linux based system, preferably running Debian.

Start of by cloning this repository.

## Ollama
It is required to set up two LLM-models in Ollama.

Initially, install Ollama following [these](https://ollama.com/download) instructions.
To download the first model and initiate the Ollama API, run the following:

`ollama run llama3.1:8b`

Next, the fine-tuned model shall be added, run:
```bash
cd threat-actor-detector/finetuned_models
ollama create ioc_parser
ollama run ioc_parser
/bye
```
In the last step, make sure the cwd contains the 'Modelfile'.

Note: It is advised to run this application GPU accelerated, make sure to install the drivers for the dedicated GPU in the system.

## API
To run the back end API, initially an environment shall be created:
```bash
cd threat-actor-detector
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install .
```
Next, create an .env file:

```bash
touch src/api/.env
```
The file content should be according to [this](https://github.com/jakob029/threat-actor-detector/blob/main/docs/run_instructions.md#linux-and-wsl-or-mac-os-1) 


Now, the service file needs to be placed system directory:
```bash
cp services/api.service /etc/systemd/system
```
Then start the API and set it to auto start on startup:
```bash
sudo systemctl enable api
sudo systemctl start api
```

## Vector database
If this application is run on a separate machine (or VM) than the API, use the same steps to set up the python environment. Otherwise, the same environment will be used in this step.

Set up the .env according to [these](https://github.com/jakob029/threat-actor-detector/blob/main/docs/run_instructions.md#linux-and-wsl-or-mac-os-2) instructions.

Then copy the service file and initiate the service:
```bash
cp services/vector_db.service /etc/systemd/system
sudo systemctl start vector_db
sudo systemctl enable vector_db
```
The vector database will then start to build the embedding. This will take approximately 1 minutes on a modern CPU if not GPU accelerated.

## Frontend
Initially, set up the .env file according to [these](https://github.com/jakob029/threat-actor-detector/blob/main/docs/run_instructions.md#for-forntend) instructions.

Then, set up the service file:
```bash
cp services/frontend.service /etc/systemd/system
sudo systemctl start frontend
sudo systemctl enable frontend
```

## SQL database

Initially, MySQL shall be [installed](https://docs.vultr.com/how-to-install-mysql-on-debian-12) and initiated with [user accessible from the API](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql), following the linked instructions.

Then set up the tables and procedures found [here](https://github.com/jakob029/threat-actor-detector/tree/main/src/database).

# Developer instructions

The Python code in this application shall be run using python version 3.10 or newer.
Older versions may result in package errors.

Clone the repository
```bash
git clone https://github.com/jakob029/threat-actor-detector.git
cd threat-actor-detector
```

## Set up Python environment
### Linux (and WSL) or Mac OS
```bash
sudo apt update
sudo apt install python3-venv
python3 -m venv .env
source .env/bib/activate
pip install -r requirements.txt
```
### Windows
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Set up environment variables

### For API

#### Linux (and WSL) or Mac OS
First, create a file in the given to this path: ./threat-actor-detector/src/api/.env
```bash
touch threat-actor-detector/src/api/.env
```

Then, write the following to the file:
```bash
# LLM options
TAD_LLM_MODEL=llama3.1                    # Model to use
TAD_LLM_ADDRESS=http://100.77.88.10       # Ollama address
TAD_LLM_PREPROPT_PATH=./src/api/prepromt  # Preprompt path

# Database options
TAD_MYSQL_HOST=100.77.88.30  	# MySQL host
TAD_MYSQL_PASSWORD=<PASSWORD>   # User password
TAD_MYSQL_DATABASE=tad      	# Database name
TAD_MYSQL_USER=<USER>          	# User name
IOC_MYSQL_DATABASE=ioc_apt_mapping

API_ADDRESS=10.40.0.40

# Vector database options
VECTOR_DB_HOST=100.77.88.70     # Vector database host address
VECTOR_DB_PORT=5000             # Vector database host open port
```

### For vector database API

#### Linux (and WSL) or Mac OS

The following describes how to create a .env file for the vector database API.

First, create a file in the given to this path: threat-actor-detector/src/vector_db_api/.env

```bash
touch threat-actor-detector/src/vector_db_api/.env
```

Then, write the following to the file:
```bash
# Database options
TAD_MYSQL_HOST=100.77.88.30  	     # MySQL host
TAD_MYSQL_PASSWORD=<PASSWORD>        # User password
TAD_MYSQL_DATABASE=ioc_apt_mapping   # Database name
TAD_MYSQL_USER=<USER>          	     # User name

CHROMA_DB_ADDRESS=10.50.0.50
```


### Windows
Execute the following in the local environment:
```powershell
set TAD_LLM_MODEL=llama3.1
set TAD_LLM_ADDRESS=http://100.77.88.10
set TAD_LLM_PREPROPT_PATH=./src/api/prepromt

set TAD_MYSQL_HOST=100.77.88.30
set TAD_MYSQL_PASSWORD=<PASSWORD>
set TAD_MYSQL_DATABASE=tad
set TAD_MYSQL_USER=api
```

## Push code to github
Initially create a local branch:
```bash
git checkout -b <BRANCH_NAME>
```

Then, complete the code edits intended.

Make sure the cude edits pass the automated test by running:
```bash
tox
```

Then do the following for each edited file:
```bash
git add <FILE_PATH>
```

Make a local commit by running:
```bash
git commit -m "<COMMIT_MESSAGE>"
```

Finaly, push the commit to github:
```bash
git push --set-upstream origin <BRANCH_NAME>
```

Once this is complete, you can initale a pull requests on github.
This will initiate the process of pushing the code to the main branch,
utilizing automatic checks and code review to certify a satisfactory
result.

Once the code has been merged to the main branch, run:
```bash
git checkout main
git pull
```

To resync the local repository to the current main branch on github.
