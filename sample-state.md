```javascript
{
  entities: {
    guinea_pigs: {
      10: {
        id: 10, 
        name: pickle, 
        age: 3, 
        sex: F, 
        owner_id: 1
      }, 
      11: {
        id: 11, 
        name: charlie, 
        age: 5, 
        sex: M, 
        owner_id: 2
      }, 
      12: {
        id: 12, 
        name: squeegee, 
        age: 1, 
        sex: M, 
        owner_id: 1
      },
      13: {
        id: 13, 
        name: muffy, 
        age: 3, 
        sex: F, 
        owner_id: 3
      }
    },
    members: {
      1: {
        id: 1, 
        email: karaliu@gmail.com,
        first_name: kara,
        last_name: liu, 
        location: 10001, 
        guineaPigIds: [10, 12]
      },
      2: {
        id: 2, 
        email: angelaliu@gmail.com, 
        first_name: angela, 
        last_name: liu, 
        location: 10012, 
        guineaPigIds: [11]
      },
      3: {
        id: 3, 
        email: cindyliao@gmail.com, 
        first_name: cindy, 
        last_name: liao, 
        location: 10007, 
        guineaPigIds: [13]
      }
    }, 
    bookings: {
      20: {
        id: 20, 
        start_date: 2030-11-14 07:30:00, 
        end_date: 2030-11-20 20:00:00, 
        sitter_id: 1, 
        owner_id: 2, 
        gpig_id: 11
      }
      21: {
        id: 21, 
        start_date: 2030-12-01 10:00:00, 
        end_date: 2030-12-20 10:00:00, 
        sitter_id: 3, 
        owner_id: 1, 
        gpig_id: 10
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