# Naukri Daily Profile Updater

Automatically "touches" your Naukri profile once a day (toggles a trailing
period on your Resume Headline and saves) so it shows up as recently updated
in recruiter searches — without you having to log in manually every morning.

This is unofficial browser automation (via Selenium), not a feature provided
by Naukri. Keep it to once a day so your account doesn't look bot-like.

## 1. Install Python

If you don't already have it: download Python 3.10+ from
https://www.python.org/downloads/windows/ and check "Add Python to PATH"
during install.

You'll also need **Google Chrome** installed (the script drives Chrome
directly — no separate ChromeDriver download needed, `webdriver-manager`
handles that automatically).

## 2. Install dependencies

Open Command Prompt or PowerShell in this folder and run:

```
pip install -r requirements.txt
```

## 3. Add your credentials

1. Copy `.env.example` to a new file named `.env` in the same folder
2. Open `.env` and fill in your real Naukri email and password
3. Keep this file private — don't share it or upload it anywhere

## 4. Test it manually first

```
python naukri_updater.py
```

Check `update_log.txt` in this folder — it should say "Daily profile update
completed successfully". If it fails, see Troubleshooting below.

## 5. Schedule it with Windows Task Scheduler

1. Open **Task Scheduler** (search for it in the Start menu)
2. Click **Create Basic Task** (right panel)
3. Name it something like "Naukri Daily Update", click Next
4. Trigger: choose **Daily**, pick a time (e.g. 8:00 AM), click Next
5. Action: choose **Start a program**, click Next
6. Program/script: browse to your Python executable, e.g.
   `C:\Users\<you>\AppData\Local\Programs\Python\Python312\python.exe`
   (run `where python` in Command Prompt if unsure)
7. Add arguments: `naukri_updater.py`
8. Start in: the full path to this folder, e.g.
   `C:\Users\<you>\naukri-auto-update`
9. Finish, then find the task in the list, right-click → Properties →
   check **"Run whether user is logged on or not"** if you want it to run
   even when you're not logged in (it'll ask for your Windows password once)

Your profile will now update automatically every day at the time you chose.

## Troubleshooting

- **Script times out on login**: Naukri sometimes shows an OTP prompt for
  logins from a new location/device. Run the script manually once
  (`python naukri_updater.py` after temporarily setting `headless=False` in
  `build_driver()` in the code) to clear it, then automation should resume
  working.
- **"Could not find element" errors**: Naukri occasionally changes their
  page layout, which breaks the CSS/XPath selectors in the script. Open your
  profile page in Chrome, right-click the Resume Headline edit (pencil) icon
  → Inspect, and update the selectors in `touch_resume_headline()` in
  `naukri_updater.py` to match.
- **Nothing happens / Chrome flashes and closes**: set `headless=False` in
  `build_driver(headless=True)` temporarily so you can watch the browser and
  see where it's getting stuck.

## A note on frequency and account safety

Running this once a day mimics normal user behavior and is how most people
use this kind of script. Running it many times a day, or scraping/automating
other actions beyond this small edit, increases the chance Naukri's systems
flag the account for unusual activity.
