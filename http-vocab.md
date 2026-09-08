request : the call that the client sends to the server about the details of the request including the type of request, body, query, path.
responce : it is the message that the servers send post proccessing the request which includes the status code of the request with a body


status code only live on the responce as it when the user sends the request at that time the server has not processed the request and the status is generated post request has been processed by the server

get - safe , idempotent - to fetch something form the server
post - not safe, not idempotent - to create a new record
patch - not safe, not idempotent - to update a existing record like amount + 500
delete -not safe, idempotent - to delete a existing record
put -not safe, idempotent - to update a record 

safe means nothing changes on the server
idempotent means that even if the request is fired n number of time the result is same as when it was fired 1st time


path is the only the part of the url after the host 
query is a filter that used to filter the record 


query string : assigns specific values to parameters allowing a web browser to pass extra info to the server
body is what we send along with a request that contains some data that the server needs to work upon

200- responce ok
201 - new record created
4xx - something broke on the client side
5xx - something broke on the server side
404 - not found
204 - ok with no responce
401 - unauthorized

400 means something was wrong with the request we sent and 500 means something broke on the server side 


json body : is a string of text that we send to the to the backend server 

content-type defines the type of body we send to the server as data is transfered as byte over the network so we define a content-type that the server first reads then praces the body and then reads it 