You are using Powell Teams API, but you observed that not all the results are displayed when you call an endpoint. Indeed, we use server-side pagination, and depending on endpoints return a limited number of results per page. You want to retrieve all the results in all the pages ?
Here is how to do so:

We assume there that you already have a flow able to authenticate against Powell Teams API, and able to get an Powell Teams API result.
We will take the example of the external users report endpoint (https://apiteams.powell-software.com/beta/reports/externalusers).
Before handling pagination, you should have a result like so:
![image](https://user-images.githubusercontent.com/56602287/212659101-2e60980c-48f2-4fd4-b570-762a5990639d.png)


What's important to note there, is the @odata.nextLink at the end of the response Body. We will take advantage of this, to get all the results

