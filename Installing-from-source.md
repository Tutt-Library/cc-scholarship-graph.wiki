Instructions for installing [Colorado College Scholarship Database][CC_SCHOLARS] for local software development.

## General Steps
1. Create a Python 3.6 Virtual Env
    1.  Download or install the latest Python Version from [python.org](http://python.org/) for your
        operating system.
    1.  In your directory, create a local python environment with `python -m venv py3-env`.
    1.  Activate your new **py3-env** depending on your operating system: For Linux/Mac use
        `source {path-to-py3env}/bin/activate`, for Windows Command Line `py3-env\bin\activate.bat`.
1. Clone Code Repository, `(py3-env)> git clone https://github.com/Tutt-Library/cc-scholarship-graph.git`
1. Change directories to the cloned repository, `cd cc-scholarship-graph`
1. Install dependencies with PIP, `pip install -r requirements.txt`




[CC_SCHOLARS]: https://scholars.coloradocollege.edu/