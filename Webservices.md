# About
Currently the only webservices provided are for accessing the database. We are currently moving to more functionality being provided so frontend has less work. Ultimately, all major functionality will be provided by the backend. They return JSON objects unless otherwise stated.

Parameters are passed through in the form of URL endpoints (ex. URL/service/?endpoint=value)

JSON Payload describes what is send to the webservice.
# URL
The current URL is:
'''
derkle.pythonanywhere.com
'''
This is subject to change. Best practice is to use constant defined for this URL and change it as needed instead of refactoring.
# All Webservices
## Ideas
### /ideas (GET)
* Returns a list of ideas objects
* Parameters (optional):
	- ideaId (Int)
    - sort (newest, oldest, likes)
    - category (Category Object)
    - author (String: User Email)
### /ideas (POST)
* Post an idea
* JSON Payload:
	- Idea Object

## Comments
### /comments (GET)
* Returns a list of comment objects
* Paramters:
	- ideaId (Int)
### /comments (POST)
* Post a comment on a specific ideaId
* Parameters:
	- ideaId (Int)
* JSON Payload:
	- Comment Object

## Authorization
### /authorize (POST)
* Authroize a Google login
* See: https://developers.google.com/identity/sign-in/ios/backend-auth
* Parameters:
	- userId (String: Google Client ID)
    - token (String: Google Authorization Token)

## Categories
### /categories (GET)
* Returns a list of all categories (used in sorting ideas)
* Parameters: None
### /categories (POST)
* Post a new category (to be used in sorting ideas)
* Parameters:
	- title (String) - title of the category
