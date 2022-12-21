```js
  {
    entities: {
      listings: {
        1: {
          id: 1,
          listing_agent_id: 10885,
          status: 'pending'
          address: "180 Geary street",
          city: 'san francisco',
          state: 'CA',
          zip: 94122,
          type: 'apartment',
          price: 1,000,000,
          beds: 5,
          baths: 2,
          sqft: 1000,
          lot: 1
          listing_data: Dec 20, 2021,
          description: "Loacated in the center of san francisco, next to many luxuary store and two biggest shopping mall in bay area",
          index_img_url: "https://images.pexels.com/photos/323705/pexels-photo-323705.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1",
          garage: 0,
          built_year: 1990,
          
        },
        2: {
          id: 2,
          listing_agent_id: 18,
          status: 'sale'
          address: "30 Santa Clara Ave",
          city: 'san francisco',
          state: 'CA',
          zip: 94127,
          type: 'Single Family Residential',
          price: 5,000,000,
          beds: 4,
          baths: 4,
          sqft: 3891,
          lot: 2
          listing_data: April 20, 2021,
          description: "
          Beautiful Mediterranean Home is updated and remodeled. It is approximately 3,891 square feet per appraiser. 4br 4 bath home with custom brick entryway, many arched windows, and detailed moldings throughout the property. Formal living room and dining room. Kitchen with custom-",
          index_img_url: "https://images.pexels.com/photos/14265257/pexels-photo-14265257.jpeg?auto=compress&cs=tinysrgb&w=600",
          garage: 1,
          built_year: 1925,
        }
      },
      users: {
        520: {
          id: 520,
          email: "fatpiggy@gmail.com",
          favorites:[7865, 3453]
        },
        250: {
          id: 250,
          email: "hungryhippo@yahoo.com"
        }
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      sessionErrors: ["Incorrect username/password combination"],
      homeForm: ["Home information cannot be blank"],
      search: ["Address is out of bounds or doesn't exist"]
    },
    session: { currentUserId: 520 }
  } 
 
```

---