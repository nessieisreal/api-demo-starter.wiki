# Frequently Asked Questions

**I cannot start the server. The error says `Address already in use.`**  

Most likely the last time you killed your python server, it did not fully stop running and is clogging up the port you are trying to use (i.e. port 5000).  

The following command will find all of the python processes running on your machine.  
```
ps -ax | grep python
```  

If the result of that command looks similar to this: 