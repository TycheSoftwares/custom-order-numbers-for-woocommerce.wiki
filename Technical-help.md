1. I'll need to use custom order numbers via rest API.
```
For getting the Custom Order Number from the Rest API response you need to use the "number" variable instead of "id" variable. As you can see in this screenshot: https://prnt.sc/1tuxgqe which shows the API response, the number variable shows the correct custom order number.
So in the code from where you are fetching the order id from the API response there, you will need to use the number variable and then it should be passed.
```