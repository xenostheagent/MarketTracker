hello, welcome!
Commands (in C:\Users\xenos\OneDrive\Desktop\marketplace_tracker): 

Program: 
Start the Entire Program: python scheduler.py start
Stop the Entire Program: python scheduler.py stop
	Note: If changes are made to the configurations or any of the files scheduler needs to be stopped and then started again
Check Program Run Status: python scheduler.py status
Run an Individual Search (must be listed and titled in config.json): python scheduler.py run-now "BMW Z3 Annapolis"
Run the Scraper Directly: python scraper.py "FACEBOOK MARKETPLACE URL"

Dashboard (in separate powershell terminal): 
Open the Dashboard: python -m streamlit run app.py
Open Direct SQLite Database (requires DB Browser for SQLite install): marketplace.db
Change Searches/Intervals: edit config.json 
