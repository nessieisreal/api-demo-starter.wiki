This step includes creating a transfer and sending it to the API via a POST request.  See the documentation for POST Transfers for information on what data is necessary to create a transfer object.  

http://api.reimaginebanking.com/documentation#!/Transfer/post_accounts_id_transfers

In `routes.py`, below the GET accounts endpoint that we just implemented, find the below code.  

```python
@app.route('/transfer', methods=['POST'])
def postTransfer():
	return redirect("/index", code=302)
```  

This is where the logic for POSTing a transfer to the API will be implemented.  When navigating to `localhost:5000/index` you will see the home.html page displayed on the screen.  On the right side you will see a Transfer Money section.  Data can be inputted into this section, but currently nothing happens when tapping the Submit button.  This button triggers the `postTransfer` method, but that method just redirects back to the same page with no logic.  Let's start by grabbing user input and storing it in variables.  This input will later be used to construct a Transfer object to send to the API.  

```python
...
def postTransfer():
    fromAccount = request.form["fromAccount"]
    if fromAccount == "":
        return redirect("/index", code=302)
	
    toAccount = request.form["toAccount"]
    if toAccount == "":
        return redirect("/index", code=302)
...
```  

This code stores the ID of the account to pay from (grabbed from the HTML form submission) and the ID of the account to pay to (also grabbed from the form submission).  These values are then validated to make sure they are not empty.  

Grab the rest of the values from the form submission.  

```python
...
try:
    amount = float(request.form["amount"]) # need to convert to an int or this fails
except ValueError:
    amount = ""
	
description = request.form["description"]
...
```  

Set the other necessary values that are not included in the form.  

```python
...
medium = "balance";
dateObject = datetime.date.today()
dateString = dateObject.strftime('%Y-%m-%d')
...
```  

Now that we have all the data necessary to create the body of the request, set that up.  

```python
...
body = {
    'medium' : medium,
    'payee_id' : toAccount,
    'amount' : amount,
    'transaction_date' : dateString,
    'description' : description
}
...
```  

Now that we have the body of the request created, we need to make the actual POST request to the API to create this transfer object.  

First create the URL for the request according to the documentation for POST transfers (see link above).  

```python
...
url = "http://api.reimaginebanking.com/accounts/{}/transfers?key={}".format(fromAccount, apiKey)
...
```  

Make the POST request, and redirect the user back to the home page.  

```python
...
response = requests.post(
    url,
    data=json.dumps(body),
    headers={'content-type':'application/json'})

print response.text

# redirect user to the same page, which should now show there latest transaction in the list
return redirect("/index", code=302)
...
```  

The print statement is added so that we can validate that the Transfer is actually created.  We will show the created transfers on the home screen in Step 4.

Fill in the Transfer Money form on the home screen and hit the submit button.  Check the server logs for your local web app.  You should see no crashes and the response text printed out which says "Created transaction and added it to the account."