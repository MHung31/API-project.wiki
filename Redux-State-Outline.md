## Spots
```
spots = { id: 
 {
   id: int, 
   address string, 
   avgRating: decimal,
   city: string, 
   country: string,
   updatedAt: date, 
   createdAt: date, 
   description: string, 
   lat: int, 
   lng: int, 
   name: string, 
   ownerId: int,
   previewImage: string,
   state: string,
   updatedAt: date
 }
}
```


## Session
```
session = { user: 
 {
  id: int,
  email: string,
  firstName: string,
  lastName: string,
  userName: string,
 }


```

## SpotsDetails
```
spotsDetails= { id: 
 {
  Owner: {
    id: int
    firstName: string,
    lastName: string
  },
  SpotImages: [
    {
      id: int,
      preview: boolean,
      url: string
    }
  ],
  id: int, 
  address string, 
  avgRating: deciml,
  numReviews: int,
  price: int,
  description: string,
  city: string, 
  country: string,
  updatedAt: date, 
  createdAt: date, 
  description: string, 
  lat: int, 
  lng: int, 
  name: string, 
  ownerId: int,
  previewImage: string,
  state: string,
  updatedAt: date
 }
}
```
## Reviews
```
reviews = { id: 
 {
  id: int
  createdAt: date,
  updatedAt: date,
  review: string,
  spotId: int,
  stars: int,
  userId: int
  User: {
   id: int,
   firstName: string,
   lastName: string
  }
  ReviewImages: []
 }
}
```