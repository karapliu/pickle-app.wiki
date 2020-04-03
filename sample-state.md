```javascript
{
  entities: {
    guineaPigs: {
      10: {
        id: 10, 
        name: pickle, 
        age: 3, 
        sex: F, 
        ownerId: 1
      }, 
      11: {
        id: 11, 
        name: charlie, 
        age: 5, 
        sex: M, 
        ownerId: 2
      }, 
      12: {
        id: 12, 
        name: squeegee, 
        age: 1, 
        sex: M, 
        ownerId: 1
      },
      13: {
        id: 13, 
        name: muffy, 
        age: 3, 
        sex: F, 
        ownerId: 3
      }
    },
    members: {
      1: {
        id: 1, 
        email: karaliu@gmail.com,
        firstName: kara,
        lastName: liu, 
        location: 10001, 
        guineaPigIds: [10, 12],
        bookingIds: [20, 21]
      },
      2: {
        id: 2, 
        email: angelaliu@gmail.com, 
        firstName: angela, 
        lastName: liu, 
        location: 10012, 
        guineaPigIds: [11],
        bookingIds: [20]
      },
      3: {
        id: 3, 
        email: cindyliao@gmail.com, 
        firstName: cindy, 
        lastName: liao, 
        location: 10007, 
        guineaPigIds: [13],
        bookingIds: [21]
      }
    }, 
    bookings: {
      20: {
        id: 20, 
        startDate: 2030-11-14 07:30:00, 
        endDate: 2030-11-20 20:00:00, 
        sitterId: 1, 
        ownerId: 2, 
        gpigId: 11
      }
      21: {
        id: 21, 
        startDate: 2030-12-01 10:00:00, 
        endDate: 2030-12-20 10:00:00, 
        sitterId: 3, 
        ownerId: 1, 
        gpigId: 10
      }
    }
  }
  ui: {
    loading: true/false
  }, 
  errors: {
    login: ["Incorrect username/password combination"],
    bookingForm: ["Required fields cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```