# Concept introduction
These endpoints were designed to be used with the form tag/action in HTML. However, they may just as well be used with javascript to prevent the site from reloading. The session cookies will be saved by the browser nevertheless.
You will have to submit the data with a form however. You may use [this](https://www.w3schools.com/jsref/met_form_submit.asp) method to do that.

## Endpoints

### ```POST /login```
Needs:
> Form:
>> * username = either username or email
>> * password = users password

Returns __either__:
* Problem with FlaskLogin's login procedure, 903
* Wrong password, 904
* User not found, 905
* "success", 200

- - -

### ```GET /logout```
Returns:
* Redirection to index

- - -

### ```POST /register```
Needs:
> Form:
>> * username
>> * email
>> * password

Returns __either__:
* Username taken, 901
* Email taken, 902
* Success, 200