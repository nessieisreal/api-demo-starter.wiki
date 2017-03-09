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

Run the app and view the home page in the browser by navigating to `localhost:5000/index`.  You should now see accounts displaying on the page.  However, we are not yet handling any error returned from the API, so let's handle that scenario.  

```python
...
    # if the accounts call responds with success
    if accountsResponse.status_code == 200:
        accounts = json.loads(accountsResponse.text)
        return render_template("home.html", accounts=accounts, transfers=[], format_price=format_price)
    else:
        return render_template("notfound.html")
...
```  

If there is any other status other than `200` in the response, then we want to display the `notfound.html`.  

In the next step, we are going to allow the user to transfer money between their accounts.  Only Savings and Checking accounts can transfer money.  Credit Card accounts cannot.  So let's filter out credit cards from the response.  

```python
...
    accounts = json.loads(accountsResponse.text)

    # filter out any credit card accounts (can't transfer money to/from them)
    accountsNoCards = []
    for account in accounts:
        if account["type"] != "Credit Card":
            accountsNoCards.append(account);

    return render_template("home.html", accounts=accountsNoCards, transfers=[], format_price=format_price)
...
```  

Run the app and navigate to the home page.  You should now see only Savings and Checking accounts displayed.