You are using Powell Teams API, but you observed that not all the results are displayed when you call an endpoint. Indeed, we use server-side pagination, and depending on endpoints return a limited number of results per page. You want to retrieve all the results in all the pages ?
Here is how to do so:

We assume there that you already have a flow able to authenticate against Powell Teams API, and able to get an Powell Teams API result.
We will take the example of the external users report endpoint (https://apiteams.powell-software.com/beta/reports/externalusers).
Before handling pagination, you should have a result like so:
![image](https://user-images.githubusercontent.com/56602287/212659101-2e60980c-48f2-4fd4-b570-762a5990639d.png)


What's important to note there, is the @odata.nextLink at the end of the response Body. We will take advantage of this, to get all the results.

In order to facilitate our work and understanding of the items retrieved, we will initialize two variables, one for the nextLink, one for the collection of items retrieved page per page:

![image](https://user-images.githubusercontent.com/56602287/212662977-4ba73fca-0cf4-4bfd-a861-825b41eab6ee.png)


After the first http call result, parse this result to json with the following schema `{
    "type": "object",
    "properties": {
        "@@odata.context": {
            "type": "string"
        },
        "value": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "groupId": {
                        "type": "string"
                    },
                    "created": {
                        "type": "string"
                    },
                    "title": {
                        "type": "string"
                    },
                    "templateId": {
                        "type": "string"
                    },
                    "members": {
                        "type": "integer"
                    },
                    "owners": {
                        "type": "integer"
                    },
                    "guests": {
                        "type": "integer"
                    },
                    "isArchived": {
                        "type": "boolean"
                    },
                    "visibility": {
                        "type": "string"
                    }
                },
                "required": [
                    "groupId",
                    "created",
                    "title",
                    "templateId",
                    "members",
                    "owners",
                    "guests",
                    "isArchived",
                    "visibility"
                ]
            }
        },
        "@@odata.nextLink": {
            "type": "string"
        }
    }
}`

And set the nextLink variable to the @odata.nextLink value:

![image](https://user-images.githubusercontent.com/56602287/212663233-bd5f07d4-847b-411e-94f3-e17df842b319.png)

Don't forget to save the first page of values into the variable we defined previously:

![image](https://user-images.githubusercontent.com/56602287/212665097-0c8f1d6f-7ef1-400d-888c-0456cefb66c2.png)


Once we have done this initial set up, what we want to do, is repeat these actions for every page of results provided by the API.
To do so, we have to create a loop, in which we will call the API once again, with the @odata.nextLink URL, parse the result, set the nextLink variable, and add results to our array variable, until the nextLink variable is empty:

![image](https://user-images.githubusercontent.com/56602287/212665486-02f4bcdd-3279-45a6-a967-690202739e64.png)

And it's as simple as that, your flow run might take some time getting all results, depending on how many loops needed to get all data, but in the end, all the results would be available in the array variable.
You are then free to use this data as you like, may it be to send a reporting email, a Teams message in a channel, etc...




