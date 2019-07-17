Welcome to the Moneytransfer wiki!
Money transfer app applies the use-case of Forex transfer or International Money transfer. In line of products like - XOOM or Remitly works in USA.
So, whenever user wants to transfer money, they visit any of the existing product and initiate a transfer amount request. And these apps are like middle agent, they act as a bridge between the users and the banks who actually do the transfer.

In this case , we have just used a very simple use case - Where we have exposed total three REST endpoints - /moneytransfer (POST) and /moneytransfer/{transid} (GET), /paymentgateway/updatetransfer/{transid}/{status}.

First Endpoint - /moneytransfer (POST)
This is the first endpoint needs to be called whenever user initiate a money transfer, i.e. User requested to transfer. In this case , API accept the request and with all necessary fields for transfer and after doing some VAlidation using third party API (Assumption) , it stores in the database.

Second Endpoint - /moneytransfer/{transid} (GET)
This endpoint can be accessed by user to see the current status of the transaction. Usually when transaction completed, status become "Transfer Completed".

Third Endpoint - /paymentgateway/updatetransfer/{transid}/{status}
This endpoint is by the payment gateway or the banks which will notify this app that the required payment processing is completed and payment transfer done. So it set the "In Progress" state to "Completed".