The THYF application is exposed to external services (such as the browser interface) through a Web API.  Leveraging C# and Microsoft's WebAPI 2 framework, we can create a RESTful JSON service.  Details regarding available APIs are provided below.

* `User` controller
  * `GET /api/User`
    <br>
    This allows you to retrieve all users currently in the system.
    <br>
    **Parameter data:** `None`
    <br>
    **Returns:** `WebUser[]`
  * `GET /api/User/<id>`
    <br>
    This allows you to retrieve the user with the given ID.
    <br>
    **Parameter data:** `id = user ID`
    <br>
    **Returns:** `WebUser`
  * `GET /api/User?email=<email>`
    <br>
    This allows you to retrieve the user with the given e-mail address, if one exists.  If no such user exists, null is returned.
    <br>
    **Parameter data:** `email = user e-mail address`
    <br>
    **Returns:** `WebUser | null`
  * `POST /api/User`
    <br>
    This allows you to create a new user account, returning the new ID.
    <br>
    **Parameter data:** `WebUser - user information`
    <br>
    **Returns:** `int - ID`
  * `PUT /api/User/<id>`
    <br>
    This allows you to update the user with the given ID.
    <br>
    **Parameter data:** `id = user ID`, `WebUser - user information`
    <br>
    **Returns:** `int - ID`

* `Login` controller
  * `GET /api/Login`
  * `POST /api/Login`
  * `DELETE /api/Login`

* `FrostyRegistration` controller
  * `GET /api/FrostyRegistration`
  * `POST /api/FrostyRegistration`

* `BFKSRegistration` controller
  * `GET /api/BFKSRegistration`
  * `POST /api/BFKSRegistration`