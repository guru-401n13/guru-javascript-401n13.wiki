The different roles of OAuth (Terminology of the parties involved):

Client - The Third-Party Application: it is the application that is attempting to get access to the user's account. It needs to get permission from the user before it can do so.

Resource Server - The API: It is the API server used to access the user's information. Most likely Google, Facebook, etc.

The Authorization Server: It is the server that presents the interface where the user approves or denies the request. The resource server and authorization server can be the same server or separate servers. Most likely Google, Facebook, etc.

Resource Owner - The User: The person who is giving access to some portion of their account.