## Prerequisites :clipboard: 
Running and installing voip requires [Python 3](<https://python.org/downloads>) and on Windows: [C++ Redistributables](<https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170>). Make sure you have them installed before doing anything.

## Instructions :bookmark_tabs: 

### Quickstart :stopwatch:
Installation has been made extremely simple by the `setup.bat` and `setup.sh` scripts located in the project's `scripts/` directory. Run the setup batch script (`scripts/setup.bat`) for Windows installation, and the shell setup script (`scripts/setup.sh`) for Unix.

### From the Terminal :desktop_computer: 
The following is for linux use:

```bash
git clone https://github.com/McSnurtle/voip.git \
cd voip
python -m venv venv
source ./venv/bin/activate
pip install --upgrade -r requirements.txt
```