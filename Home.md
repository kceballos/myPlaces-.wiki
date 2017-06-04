# High Level Game Plan

Here are some more project details

## How this project works

User visits place that is memorable. User opens up this app to store a record of visiting + some relevant comments. What is stored: lat, long, comments, restaurant name.

(Optional: custom image pulled in by user).

## Information Schema 

```json

{
  "users": {
    "id": {
      "name": "<string>",
      "email": "<gmail>",
      "visited": {
        "placeId": "commentId" 
      }
    }
  },
  "places": {
    "id": {
      "lat": "<Number>",
      "lng": "<Number>",
      "name": "<string>",
    }
  },
  "comments": {
    "id": {
      "description": "<string>",
      "title": "<string>"
    }
  }
}
```

## Implementation

1. Get familiar with firebase. Do tutorials, follow one of their step by steps, etc
2. Create a firebase.js file that handles all the different ways you will query / update firebase
 * ie: addNewUser
 * addNewPlace
 * searchForMyPlaces
3. Create flux based UI
4. Set up firebase authentication
5. Google maps that pulls in places 