

|Backend |Frontend| Description/components |
|-------|-------| -------| 
|`/` | `/`|Splash page|
|`POST /api/users`| `/signup` | owner registration form |
|`POST /api/users/session` | `/login` | login form |
| `DELETE /api/users/session` | |logout|
| `POST /api/businesses` | `/business` | business owner/business registration form; create services|
| `PATCH /api/businesses/id` | `/business/id/edit/` | edit business and services|
| `DELETE /api/businesses/id` | `/business/id/edit/` |delete business or services|
| `GET /api/appointments` | `/provider/appointments`|appointments index (user Switch to render upcoming appts or completed appts)`|
| `PATCH /api/appointments/id`| `/provider/appointments`  |provider: toggle done status of appointments|
| `...web sockets???...`| `modal`  |provider: notification for incoming appt request + option to accept or decline|
| `POST /api/vehicles`| `/vehicle`  |add a vehicle |
| `PATCH /api/vehicles/id`| `/vehicle/id/edit`  |update vehicle stats |
| `DELETE /api/vehicles/id` | `/vehicle/id/edit`  |remove a vehicle |
| `POST /api/appointments` | `modal`  |user dashboard: create appointment form |
| `GET /api/appointments` | `/` |upcoming appointments index |

### # UI notes 
* After a provider registers, they can add a business:
* They enter business info such as name, location, etc…
* They can add services via checkboxes. After submitting, business & services are created and database will add service ids into array of service ids 
* Appointment flow:
   * Dashboard displays recommended services, color-code by urgency
   * Click on a recommended service to initiate provider search (filtered by service type and shop location)
   * Click on a service provider → open modal to input preferred dates and times for service; submit sends the 
     request to provider
   * Provider reviews request, books specific appointment time and sends back to owner OR declines request 
























