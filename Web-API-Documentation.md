The THYF application is exposed to external services (such as the browser interface) through a Web API.  Leveraging C# and Microsoft's WebAPI 2 framework, we can create a RESTful JSON service.  Details regarding available APIs are provided below.

* `User` controller
  * `GET /api/User`
  * `GET /api/User/<id>`
  * `GET /api/User?email=<email>`
  * `POST /api/User`
  * `PUT /api/User/<id>`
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