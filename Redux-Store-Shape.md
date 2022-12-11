## Store Shape

```

store = {
session: {
   user: {}
},
spots: {
  [spotId]: {
      spotData,
  }
},
oneSpot: {
  [spotId]: {
     SpotImages: [imagesData],
     Owner: {
         ownerData,
    },
  },
},
reviews: {
   [reviewId]: {
      User: {
         userData,
      },
      ReviewImages: [imagesData],
      },
   }
// Note: Bookings has not been added to the store yet, but the shape will be as follows: 
 bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
    },
    spot: {
      [bookingId]: {
        bookingData,
      },
    },
  },
};

```


