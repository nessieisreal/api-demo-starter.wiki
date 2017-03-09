# Step 2 - GET Accounts  

This step will include making a GET request to the API to retrieve all of your user's accounts and then displaying them on the screen.  

Open `routes.py` and find the below code.  

```python
# This route loads the home screen.  Get all data necessary and pass it to the view. 
@app.route('/')
@app.route('/index')
def index():
	return render_template("home.html", accounts=[], transfers=[], format_price=format_price)
```  

When navigating to `localhost:5000/index`, the user will see home.html displayed on the screen.  Because there is an empty array of accounts (`accounts=[]`) being passed to the template, there will be none displayed on the screen.  Let's fix that.  

First step is to create the URL for the request.  This is the URL we will use to request the accounts.
```python
...
def index():
    # create the URL for the request
    accountsUrl = 'http://api.reimaginebanking.com/accounts?key={}'.format(apiKey)
...
```  

Make the request using this URL and store the response.  
```python
...
    accountsUrl = 'http://api.reimaginebanking.com/accounts?key={}'.format(apiKey)

    # make call to the API endpoint
    accountsResponse = requests.get(accountsUrl)
...
```  

Check the response to make sure that it was a success (i.e. 200 for a GET request).  If so, store the returned accounts in an array, and pass that array to the template.  

```python
...
    # make call to the API endpoint
    accountsResponse = requests.get(accountsUrl)
    
    # if the accounts call responds with success
    if accountsResponse.status_code == 200:
        accounts = json.loads(accountsResponse.text)
        return render_template("home.html", accounts=accounts, transfers=[], format_price=format_price)
...
```