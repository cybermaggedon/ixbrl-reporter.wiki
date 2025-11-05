# Getting an Initial Example to run on Ubuntu 24.04
_This procedure results in a file called accts.html which can be viewed in firefox/chrome and has ixbrl tags in it._

## The Procedure
open a bash shell.\
This procedure expects you to run the ixbrl-reporter python code in a Virtual Environment (venv).  
* Install venv support by:
```
sudo apt install python3-venv
```
_This is going to create a sub-directory below the current directory and populate that new sub-directory._
* Download ixbrl-reporter and get a version of it\
_please ignore warnings about a detached HEAD_
```
git clone https://github.com/cybermaggedon/ixbrl-reporter.git
cd ixbrl-reporter
git checkout v1.2.0
```
* Setup a venv
```
python3 -m venv .venv
```
* To activate this virtual environment, run:
```
source .venv/bin/activate
```
* Install the ixbrl-reporter into the venv
```
pip install .
```
* Trial the ixbrl-reporter
```
ixbrl-reporter config.yaml report ixbrl > accts.html
firefox accts.html&
```
voila

* If you want to leave the virtual environment, you can run: 
```
deactivate
```

## Weaknesses
This procedure creates a venv with ixbrl-reporter in it.\
Thinking ahead ... ixbrl-reporter-jsonnet should be used in conjunction this this, so the venv should probably contain both these projects (as sub directories)

## symptoms which may relate to the need to follow the above

The command 'python3 ixbrl_reporter' yields the message
ImportError: attempted relative import with no known parent package


The command 'ixbrl_reporter' yields the message
ixbrl_reporter: command not found

The command 'pip install .'
error: externally-managed-environment ... try apt install python3-xyz ... See /usr/share/doc/python3.12/README.venv for more information

## Versions
* Ubuntu 24.04 (Oct 2025)
* Python 3.12.3
* ixbrl-reporter v1.2.0