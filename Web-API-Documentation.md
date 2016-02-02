The THYF application is exposed to external services (such as the browser interface) through a Web API.  Leveraging C# and Microsoft's WebAPI 2 framework, we can create a RESTful JSON service.  Details regarding available APIs are provided below.

### `User` controller ###
  * `GET /api/User`
    <br>
    This allows you to retrieve all users currently in the system.
    <br>
    _Parameter data:_ `None`
    <br>
    _Returns:_ `WebUser[]`

  * `GET /api/User/<id>`
    <br>
    This allows you to retrieve the user with the given ID.
    <br>
    _Parameter data:_ `id = user ID`
    <br>
    _Returns:_ `WebUser`

  * `GET /api/User?email=<email>`
    <br>
    This allows you to retrieve the user with the given e-mail address, if one exists.  If no such user exists, null is returned.
    <br>
    _Parameter data:_ `email = user e-mail address`
    <br>
    _Returns:_ `WebUser | null`

  * `POST /api/User`
    <br>
    This allows you to create a new user account, returning the new ID.
    <br>
    _Parameter data:_ `WebUser - user information`
    <br>
    _Returns:_ `int - ID`

  * `PUT /api/User/<id>`
    <br>
    This allows you to update the user with the given ID.
    <br>
    _Parameter data:_ `id = user ID`, `WebUser - user information`
    <br>
    _Returns:_ `int - ID`

### `Login` controller ###
  * `GET /api/Login`
    <br>
    This allows you to determine if a user is logged in, and, if so, to retrieve their information.
    <br>
    _Parameter data:_ `None`
    <br>
    _Returns:_ `WebUser - currently authenticated user`

  * `POST /api/Login`
    <br>
    This allows you to attempt to log in with your Rose-Hulman Kerberos credentials.
    <br>
    _Parameter data:_ `WebLogin - login information`
    <br>
    _Returns:_ `int - user ID`

  * `DELETE /api/Login`
    <br>
    This allows you to log out (by removing the user's session cookie).
    <br>
    _Parameter data:_ `None`
    <br>
    _Returns:_ `Nothing`

### `FrostyRegistration` controller ###
  * `GET /api/FrostyRegistration`
  * `POST /api/FrostyRegistration`

### `BFKSRegistration` controller ###
  * `GET /api/BFKSRegistration`
  * `POST /api/BFKSRegistration`