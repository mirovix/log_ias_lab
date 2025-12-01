# Log automatically to DEI Ias Lab — *Windows Version*

This script allows you to automatically log into the DEI IAS Lab from Windows.

## Installation
Open **PowerShell** and run:

```powershell
mkdir $HOME\log_ias_lab
cd $HOME\log_ias_lab
git clone https://github.com/mirovix/log_ias_lab.git
```

## Configure
Install the dependencies:

```powershell
cd $HOME\log_ias_lab\log_ias_lab
py -3 -m pip install -r requirements.txt
```

Set the environment variables (persistent):

```powershell
setx DEI_USER "your_username"
setx DEI_PASSWORD "your_password"
setx DEI_LAB_NAME "DEI/O | SSL Lab"
```

> ⚠️ You must close and reopen PowerShell for the variables to load.

## Usage

```powershell
cd $HOME\log_ias_lab\log_ias_lab
py -3 log_ias_lab
```

## Usage as a Scheduled Task (runs at 11:00 on weekdays)

1. Open **Task Scheduler**.
2. Click **Create Task…**
3. Set:
   - **Name:** Log IAS Lab  
   - **Run whether user is logged on or not**  
   - **Run with highest privileges**

### Trigger
- **New…**
- Daily
- **11:00**
- Set **Days:** Monday → Friday
- Confirm

### Action
- **New…**
- Program/script:

```
powershell.exe
```

- Add arguments:

```powershell
-ExecutionPolicy Bypass -NoProfile -Command "cd $env:USERPROFILE\log_ias_lab\log_ias_lab; py -3 log_ias_lab >> $env:USERPROFILE\log_ias_lab.log 2>&1"
```

- Start in:

```
%USERPROFILE%\log_ias_lab\log_ias_lab
```

Confirm everything.
