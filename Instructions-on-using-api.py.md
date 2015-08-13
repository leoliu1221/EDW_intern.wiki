do python api.py and then go play with it using testcases.txt
Install any necessary python dependencies. 
pip install -r requirements.txt

Note that this is a flask script, and the address it binds to accept 2 ways of POST:
1. command line inputs with curl -d "note" -X PUSH
2. Form input using the web gui
