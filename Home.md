# High Level Game Plan

## How it works

Samaritan finds lost item. S/he logs in, takes photo and adds description. We also store the lat/long of position found (...or from image...?).

User searches for lost items near a lat/long and scrolls thru image results. If match, submits his/her phone number which gets pushed to the Samaritan via email address

## Schema

```json
{
  "founditem": {
    "itemId": {
      "lat",
      "lng",
      "description",
      "image",
      "user": "userId"
    }
  },
  "users": {
    "id": {
      "username",
      "phonenumber"
      "email"
    }
  }
}
```

## Game Plan

1. Firebase going - set up the schema above (hard code for now). Write a firebase.js module that handles all the functions related to info gathering on your db.
2. Look into geolocation based search (geofire project)
3. Look into authentication with firebase and react-native
4. Start building the UI including the gmaps + pins
5. Set up email API to send email
