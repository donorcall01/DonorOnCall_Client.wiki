### Profile Handler

This method is called when the user goes to click edit profile. 

##### Profile request 

`GET http://app.donoroncall.com/api/profile`

##### Query Params

`donoroncall_access_token` - access token obtained during login

- headers : `{ "access_token": "{donoroncall_access_token}" }`

### Response 

```JSON 

{
  "status": "ok",
  "username":"userName",
  "bloodGroup" :"bloodGroup",
  "name" :"name",
  "dob" :"dob",
  "phoneNo": "phoneNo",
  "email":"email",
  "message" : "Profile Details Loaded"
}
```
