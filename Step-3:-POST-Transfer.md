This step includes creating a transfer and sending it to the API via a POST request.  See the documentation for POST Transfers for information on what data is necessary to create a transfer object.  

http://api.reimaginebanking.com/documentation#!/Transfer/post_accounts_id_transfers

In `routes.py`, below the GET accounts endpoint that we just implemented, find the below code.  

```python
# This route should get the fields from the form and create a transfer POST request
@app.route('/transfer', methods=['POST'])
def postTransfer():
	return redirect("/index", code=302)
```  

This is where the logic for POSTing a transfer to the API will be implemented.  When navigating to `localhost:5000/index` you will see the home.html page displayed on the screen.  On the right side you will see a Transfer Money section.  Data can be inputted into this section, but currently nothing happens when tapping the Submit button.  This button triggers the `postTransfer` method, but that method just redirects back to the same page with no logic.  Let's start by grabbing user input and storing it in variables.  This input will later be used to construct a Transfer object to send to the API.  

```python
...
def postTransfer():
    # get values from the request (populated by user into the form on the UI)
    # (added some error handling here for invalid form input)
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
try:
    amount = float(request.form["amount"]) # need to convert to an int or this fails
except ValueError:
    amount = ""
	
description = request.form["description"]
```