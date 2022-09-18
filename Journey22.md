
- mbp16
  - screen sharing
  - finder go to network
  - ifconfig | grep inet
- Lunar Calendar
  - https://www.travelchinaguide.com/intro/focus/calendar.htm
  - https://www.bbgender.com/gregorian-lunar-calendar-converter/
- courses
  - https://bnmin.github.io/nlp2021sp/index.html
  - https://tinman.cs.gsu.edu/~raj/4330/sp20/
- Etc
  - one
  - two

# slack

```
$ brew update                           # Fetch the latest version of homebrew and formula.
$ brew tap homebrew/cask                # Tap the Homebrew/Cask repository from Github using HTTPS.
$ brew search slack                     # Searches all known Casks for a partial or exact match.
$ brew info --cask slack                # Displays information about the given Cask
$ brew install --cask slack             # Install the given cask.
$ brew cleanup    
```


# August

- /Users/dwyk/d/s/m6/wk
- Conda & VirtualEnv
- 



## Services

- lsof -i -P | grep -i "listen"
- jupyter
- airflow
- lstudio

- http://localhost:8888/lab/workspaces/auto-1
- http://localhost:8080/lab/workspaces/auto-1
- http://localhost:8081/

## AirFlow


#### airflow


- https://kirenz.github.io/codelabs/
- https://airflow.apache.org/docs/apache-airflow/stable/start/local.html
- conda create --name air22 --clone base
- pip install --upgrade pip
- pip install virtualenv

```
# Airflow needs a home. `~/airflow` is the default, but you can put it
# somewhere else if you prefer (optional)
export AIRFLOW_HOME=~/airflow

# Install Airflow using the constraints file
AIRFLOW_VERSION=2.3.3
PYTHON_VERSION="$(python --version | cut -d " " -f 2 | cut -d "." -f 1-2)"
# For example: 3.7
CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"
# For example: https://raw.githubusercontent.com/apache/airflow/constraints-2.3.3/constraints-3.7.txt
pip install "apache-airflow==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"

# The Standalone command will initialise the database, make a user,
# and start all components for you.
airflow standalone

# Visit localhost:8080 in the browser and use the admin account details
# shown on the terminal to login.
# Enable the example_bash_operator dag in the home page
```


- regex
  - https://www.autoregex.xyz/
- dynamic programming
  - https://labuladong.gitbook.io/algo-en/
- spacy
```
conda install -c conda-forge spacy
conda install -c conda-forge spacy-model-en_core_web_sm
```
- http://www.javanibble.com
- https://www.mtsamples.com
- https://github.com/spotify/luigi
