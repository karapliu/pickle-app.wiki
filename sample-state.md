```javascript
{
  entities: {
    guineaPigs: {
      10: {
        id: 10, 
        name: Pickle, 
        age: 3, 
        sex: F, 
        ownerId: 1
      }, 
      11: {
        id: 11, 
        name: Charlie, 
        age: 5, 
        sex: M, 
        ownerId: 2
      }, 
      12: {
        id: 12, 
        name: Squeegee, 
        age: 1, 
        sex: M, 
        ownerId: 1
      },
      13: {
        id: 13, 
        name: Muffy, 
        age: 3, 
        sex: F, 
        ownerId: 3
      }
    },
    members: {
      1: {
        id: 1, 
        email: karaliu@gmail.com,
        firstName: Kara,
        lastName: Liu, 
        zipcode: 10001, 
        aboutMe: "I love guinea pigs!",
        hostingMax: 3,
        guineaPigIds: [10, 12],
        bookingIds: [20, 21]
      },
      2: {
        id: 2, 
        email: angelaliu@gmail.com, 
        firstName: Angela, 
        lastName: Liu, 
        zipcode: 10012, 
        guineaPigIds: [11],
        bookingIds: [20]
      },
      3: {
        id: 3, 
        email: cindyliao@gmail.com, 
        firstName: Cindy, 
        lastName: Liao, 
        zipcode: 10007, 
        aboutMe: "Gpigs for life",
        hostingMax: 2,
        guineaPigIds: [13],
        bookingIds: [21]
      }
    }, 
    services: {
      30: {
        id: 30, 
        memberId: 1,
        type: 'Guinea Pig Boarding'
        price: 60, 
    bookings: {
      20: {
        id: 20, 
        startDate: 2030-11-14 07:30:00, 
        endDate: 2030-11-20 20:00:00, 
        sitterId: 1, 
        ownerId: 2
      }
      21: {
        id: 21, 
        startDate: 2030-12-01 10:00:00, 
        endDate: 2030-12-20 10:00:00, 
        sitterId: 3, 
        ownerId: 1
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
  session: { currentMemberId: 1 }
}
```