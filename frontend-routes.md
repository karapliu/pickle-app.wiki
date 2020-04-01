## Frontend Routes

How the components are organized: 
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
| Route                                  | Components                       | Details               |
|:-------------------------------------- |:-------------------------------- |:--------------------- |
| `/`                                    | `Home`                           | Home                  |
| `/login`                               | `SessionForm`                    | Log in                |
| `/signup`                              | `SignUpForm`                     | Sign up               |
| `/search/`                             | `SearchForm`                     | Searching for service |
| `/search/:inputLocation` (?)           | `SearchForm` <br> `ProfileIndex` | Search results        |
| `/members/:membersId`                  | `Profile`                        | User profile          |
| `/members/:membersId/contact`          | `ContactForm`                    | Booking a service     |
| `/account`                             | `Dashboard`                      | Member dashboard      |
| `/account/bookings`                    | `BookingIndex`                   | Members's bookings    |
| `/account/bookings/:bookingId/edit`    | `ContactForm`                    | Edit/cancel a booking |
| `/account/gpig/add`                    | `GuineaPigForm`                  | Add a guinea pig      |

