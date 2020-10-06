# API ENDPOINTS

## HOME
* **_GET/_** 

    Renders home/dashboard page or login/signup page


## USER/SESSION 
* **_POST/_** _api/user_

     Sign up a user

* **_PUT/_** _api/session/:id_

     Logs in a user

* **_DELETE/_** _api/session/:id_

     Logs out a user

## APPOINTMENTS/TODOS

* **_POST/_** _api/appointments

     Posts a new appointment

* **_POST/_** _api/todos

     Posts a new to do

* **_GET/_** _api/appointments

     Gets all the appointments

* **_GET/_** _api/todos
     
     Gets all the to dos

* **_PATCH/_** _api/todo

     Edits a to do

* **_PATCH/_** _api/appointments

     Edits an appointments

## DAILY MOTIVATIONAL QUOTES

* **_GET/_** _api/quotes_
 
    Gets all the quotes

* **_GET/_** _api/quotes/:id_

    Gets a quote

## USERS

* **_GET/_** _api/users

     Gets a list of all users

## FOLLOWING

* **_GET/_** _api/:id/usersfollowing_

     Gets a list of all the users the user is following

## FOLLOWED

* **_GET/_** _api/:id/usersfollowed_

    Gets a list of all the users following the user

## DELETING TO DOS AND APPOINTMENTS

* **_DELETE/_** _api/appointments/:appointmentId_

    destroys an appointment, permanent deletion 

* **_DELETE/_** _api/todos/:todoId_

    destroys an todo, permanent deletion 






