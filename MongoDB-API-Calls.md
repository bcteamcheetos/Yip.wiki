## __MongoDB (API) Implementation__  

A cloud bases instance of MongoDB Atlas will serve as our primary database.  In our MVC structure, objects will be sent and retrieved, to and from, using GET and POST via JSON in controller methods.   

__To post a new review__, a client will enter their review data on the new review view’s form, and that will send a JSON object with the controller page which will use an API call to open a connection and then POST into a new row in the remote MongoDB. 

__To view the list of reviews__, the MVC View for the list-page will use a controller method that runs a SELECT * GET through the MongoDB API that will populate a specific div on the list of reviews view that contains specific information for each review, including a hotlink to that specific review’s view-page that populates with that specific JSON object ID.  

__Code will be updated, replacing cars with reviews__

  ![Team Staffing Roles](images/GetAPI.png)

__To edit a review__, a temporary internal JSON object will be created as a copy and populate an edit-review view.  Once that is submitted, it will replace the changed columns in the JSON object’s MongoDB ID row (using the original ID).

 ![Team Staffing Roles](images/EditAPI.png)

__To delete a review__, the entire row will be removed. 

  ![Team Staffing Roles](images/DeleteAPI.png)


## __Independent API Implementation__ 

A Google Cloud Compute VM will be storing data on our restaurants in an easily accessible object. This VM will expose this object through the usage of a simple homebrew API that will allow access to the information needed for a user to post a review. 

While posting a new review, the API will need to be called in order to populate the restaurant list. After the query is successful, the drop-down box will be populated with the available restaurants in the system. 

This API implementation is not flexible and is not intended for further use. 

## __Models__

  ![Team Staffing Roles](images/Models.png)