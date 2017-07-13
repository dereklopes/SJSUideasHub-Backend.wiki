# About
This section describes objects that are used both as JSON Payloads and as Django models.

Sometimes objects used in JSON payloads are synonymous for their respective Django models. In cases that this is not the case, it is specifically stated.

# All Objects/Models
## Idea
* Attributes:
	- ideaid (Int) : id of the idea
    - title (String) : title of the idea, user defined
    - content (String) : idea body, user defined
    - date (String) : date the idea was posted
    - category (String) : category idea is sorted into, user's    		choice
    - likes (Int) : number of likes the idea has
    - author (String) : author of the comment in the form of an 	  SJSU email address
## Comment
* Attributes:
	- commentid (Int) : id of the comment
    - ideaid (Int) : id of the idea this comment is attached to
    - comment (String) : comment body, user defined
    - author (String) : author of the comment in the form of an 	  SJSU email address

[Next Page: Webservices]()