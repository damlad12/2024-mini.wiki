## Firebase REST API Documentation

## Firebase authentication
**Endpoint:**
 `POST https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=[API_KEY]`
This endpoint is used to authenticate users with their email and password. The idToken that is returned is used to authorize requests to the Firebase Realtime database. 
**Request Headers:** 
-`Content-Type: application/json`
**Request Body:** 
{
  "email": "user@example.com",
  "password": "user_password",
  "returnSecureToken": true
}
**Response (Success):**
{
  "idToken": "token_here",
  "email": "user@example.com",
  "refreshToken": "refresh_token_here",
  "expiresIn": "3600",
  "localId": "user_id_here",
  "registered": true
}
## Firebase Realtime Database
**Endpoint:**
'POST https://miniproject-team31-default-rtdb.firebaseio.com/users/[UID].json?auth=[ID_TOKEN]'
This endpoint is used to store user scores in the Firebase Realtime Database under the user's UID. 
**Headers:**
-Content-Type: application/json




