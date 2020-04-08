## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### `session`
| Route                 | Details |
|:--------------------- |:------- |
| `POST /api/session`   | Log in  |
| `DELETE /api/session` | Log out |

### `members`
| Route                  | Details                |
|:---------------------- |:---------------------- |
| `GET /api/members`     | For the Search feature |
| `GET /api/members/:id` | Member's profile       |
| `POST /api/members`    | Sign up                |

### `services`
| Route                                   | Details                               |
|:--------------------------------------- |:------------------------------------- |
| `GET /api/members/:id/members_services` | Returns a member's services & pricing |
| `POST /api/members_services`            | Add a service                         |
| `PATCH /api/members_services/:id`       | Edit a service                        |
| `DELETE /api/members_services/:id`      | Delete a service                      |
 
### `guinea_pigs`
| Route                               | Details                      |
|:----------------------------------- |:---------------------------- |
| `GET /api/members/:id/guinea_pigs`  | Returns member's guinea pigs |
| `POST /api/guinea_pigs`             | Add a guinea pig             |

### `bookings` 
| Route                            | Details                   |
|:-------------------------------- |:------------------------- |
| `GET /api/bookings`              | Returns member's bookings |
| `GET /api/bookings/:id`          | Returns one booking       |
| `POST /api/members/:id/bookings` | Create a booking          |
| `PATCH /api/bookings/:id`        | Edit a booking            |
| `DELETE /api/bookings/:id`       | Cancel a booking          |





