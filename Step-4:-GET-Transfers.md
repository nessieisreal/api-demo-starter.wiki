## **HOMEWORK**  

Retrieve all transfers where your account is the payee and pass them to the view.

### Instructions
* Update the `/index` endpoint in `routes.py` to retrieve transfers for all of your accounts.  
* See http://api.reimaginebanking.com/documentation#!/Transfer/get_accounts_id_transfers for documentation on the GET Transfers by Account ID endpoint, which is what you should be using to retrieve the transfers.  
* The transfers should be added to an array and passed into the `render_template` method in place of the empty transfers array.

### Tips:  
* You will need to make a separate GET request for each of your accounts.
* Remember that each GET request to transfers allows you to specify whether you are retrieving transfers where the account is the payer, payee, or both.