```js
  {
    entities: {
      listings: {
        1: {
          id: 1,
          listingAgentId: 10885,
          status: pending
          address: "180 Geary street",
          city: "san francisco",
          state: "CA",
          zip: 94122,
          type: "apartment",
          price: 1,000,000,
          beds: 5,
          baths: 2,
          sqft: 1000,
          lot: 1
          listingData: Dec 20, 2021,
          description: "Loacated in the center of san francisco, next to many luxuary store and two biggest shopping mall in bay area",
          index_img_url: "https://images.pexels.com/photos/323705/pexels-photo-323705.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1",
          garage: 0,
          builtYear: 1990,
          
        },
        2: {
          id: 2,
          listingAgentId: 18,
          status: "sale"
          address: "30 Santa Clara Ave",
          city: "san francisco",
          state: CA,
          zip: 94127,
          type: "Single Family Residential",
          price: 5,000,000,
          beds: 4,
          baths: 4,
          sqft: 3891,
          lot: 2
          listingData: April 20, 2021,
          description: "Beautiful Mediterranean Home is updated and remodeled. It is approximately 3,891 square feet per appraiser. 4br 4 
                       bath home with custom brick entryway, many arched windows, and detailed moldings throughout the property. Formal 
                       living room and dining room. Kitchen with custom-",
          index_img_url: "https://images.pexels.com/photos/14265257/pexels-photo-14265257.jpeg?auto=compress&cs=tinysrgb&w=600",
          garage: 1,
          builtYear: 1925,
        }
      },
      users: {
        11: {
          id: 11,
          email: "fatpiggy@gmail.com",
          username: "pig",
          createdAt: "2022-12-28T04:13:30.148Z",
          updatedAt: 2022-12-30T18:48:12.442Z
        
        },
        25: {
          id: 25,
          email: "hungryhippo@yahoo.com",
          username: "hippo",
          createdAt: "2022-11-28T04:12:30.148Z",
          updatedAt: "2022-11-30T14:48:12.442Z"
        }
      },
      comments:{
        1:{
          id: 1,
          authorId: 5,
          listingId: 10,
          body: "Location is very good"
          },
        5:{
          id: 5,
          authorId: 588,
          listingId: 1481,
          body: "Very noisy"
          }
      },
      tours: {
          32: {
          id: 100,
          agentId: 435,
          authorId: 889,
          listingId: 98789,
          tour_time: 2024-10-09,
          message: null,
          cancelled: false
          },
          89: {
          id: 89,
          agentId: 910,
          authorId: 1234,
          listingId: 8765,
          tour_time: 2023-05-30,
          message: null,
          cancelled: false
          }
        },
      agents: {
        77: {
          id: 77,
          agentId: 56704
        },
        33: {
          id: 33,
          agentId: 654234
        }
      }
      ui: {
        loading: true/false
      },
      errors: {
        sessionErrors: ["Incorrect username/password combination"],
        homeForm: ["Home information cannot be blank"],
        search: ["Address is out of bounds or doesn't exist"]
      },
      session: { currentUserId: 11 }
  }
```

---