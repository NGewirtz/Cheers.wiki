# Sample State

```````````````
    {
      entities: {
        users: {
          1: {
            [username, profilepic]
          },
          2: {
            [username, profilepic]
          },
          3: {
            [username, profilepic]
          }
        },
        beers: {
          4: {
            [name, pic]
            [brewery_id(6)]
          },
          5: {
            [name, pic]
            [brewery_id(7)]
          }
        },
        breweries: {
          6: {
            [name]
          },
          7: {
            [name]
          }
        },
        checkins: {
          1 : {
            [rating, comment]
            [user_id(1), beer_id(4)]
          },
          2: {
            [rating, comment]
            [user_id(2), beer_id(5)]
          },
          3: {
            [rating, comment]
            [user_id(3), beer_id(4)]
          }
        },
        ui: { },
        errors: { }
      }
    };
`````````````