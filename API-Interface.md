# Prynt API Interface

## Users

### Routes

#### Create a new user
```/user/create```

##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
        	"id": "user_1_ID",
	        "username": "user1",
	        "nameFirst": "User",
        	"nameLast": "One"
        }
}
```

##### Response
```
{
        "status": true,
        "user": {
                "username": "user1",
                "nameFirst": "User",
                "nameLast": "One",
                "id": "user_1_ID"
        }
}
```

#### Get a user 
```/user/read```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
        	"id": "user_1_ID"
        }
}
```

##### Response
```
{
        "status": true,
        "user": {
                "username": "user1",
                "nameFirst": "User",
                "nameLast": "One",
                "id": "user_1_ID"
        }
}
```

#### Update a user
```/user/update```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID",
        	"nameFirst": "New User",
	        "nameLast": "New One"
        }
}
```

##### Response
```
{
        "status": true,
        "user": {
               "username": "user1",
               "nameFirst": "New User",
               "nameLast": "New One",
               "id": "user_1_ID"
        }
}
```

#### Delete a user
```/user/delete```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID"
        }
}
```

##### Response
```
{
        "status": true
}
```

## Profiles

### Routes

#### Create a new user
```/profile/create```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID",
	        "handle": "user_1_profile_1_handle_usr1hndl",
	        "profileName": "user_1_profile_1_name_Social",
	        "accounts": {
                        1: {
                            "service": "Email",
                            "handle": "user1@gmail.com"
                        },
                        2: { 
                            "service": "Instagram",
                            "handle": "user_insta_handle"
                        }
	        }
        }
}
```

##### Response
```
{
    "status": true,
    "profile": {
        "handle": "user_1_profile_1_handle_usr1hndl",
        "profileName": "user_1_profile_1_name_Social",
        "usersName": "New User",
        "user": "user_1_ID",
        "accounts": {
                    1: {
                        "service": "Email",
                        "handle": "user1@gmail.com"
                    },
                    2: { 
                        "service": "Instagram",
                        "handle": "user_insta_handle"
                    }
        },
        "id": "5b58ff0d61189a287b1f9aed"
    }
}
```

#### Get a profile 
```/profile/read```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID",
	        "profileId": "5b58ff0d61189a287b1f9aed"
        }
}
```

##### Response
```
{
    "status": true,
    "profile": {
        "handle": "user_1_profile_1_handle_usr1hndl",
        "profileName": "user_1_profile_1_name_Social",
        "usersName": "New User",
        "user": "user_1_ID",
        "accounts": {
                1: {
                    "service": "Email",
                    "handle": "user1@gmail.com"
                },
                2: { 
                    "service": "Instagram",
                    "handle": "user_insta_handle"
                }
        },
        "id": "5b58ff0d61189a287b1f9aed"
    }
}
```

#### Get all of a user's profile s
```/profile/read/all```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID"
        }
}
```

##### Response
```
{
    "status": true,
    "profiles": [
        {
            "handle": "user_1_profile_1_handle_usr1hndl",
            "profileName": "user_1_profile_1_name_Social",
            "usersName": "New User",
            "user": "user_1_ID",
            "accounts": {
                1: {
                     "service": "Email",
                     "handle": "user1@gmail.com"
                },
                2: { 
                     "service": "Instagram",
                     "handle": "user_insta_handle"
                }
            },
            "id": "5b58ff0d61189a287b1f9aed"
        },
        {
            "handle": "user_1_profile_2_handle_usr1hndl",
            "profileName": "user_1_profile_2_name_Social",
            "usersName": "New User",
            "user": "user_1_ID",
            "accounts": {
                1: {
                     "service": "Email",
                     "handle": "user1@gmail.com"
                },
                2: { 
                     "service": "Instagram",
                     "handle": "user_insta_handle"
                }
            },
            "id": "5b59001161189a287b1f9aef"
        }
    ]
}
```

#### Update a profile
```/profile/update```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID",
                "profileName": "user_1_profile_1_name_NEW_Social",
                "accounts": {
                    1: {
                         "service": "Email",
                         "handle": "user1@gmail.com"
                    },
                    2: { 
                         "service": "Instagram",
                         "handle": "user_insta_handle"
                    }
                },
                "profileId": "5b58ff0d61189a287b1f9aed"
        }
}
```

##### Response
```
{
    "status": true,
    "profile": {
        "handle": "user_1_profile_1_handle_usr1hndl",
        "profileName": "user_1_profile_1_name_NEW_Social",
        "usersName": "New User",
        "accounts": {
                1: {
                     "service": "Email",
                     "handle": "user1@gmail.com"
                },
                2: { 
                     "service": "Instagram",
                     "handle": "user_insta_handle"
                }
        },
        "id": "5b58ff0d61189a287b1f9aed"
    }
}
```

#### Delete a profile
```/profile/delete```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID",
                "profileId": "5b58ff0d61189a287b1f9aed"
        }
}
```

##### Response
```
{
    "status": true
}
```


## Transactions

### Routes

#### Initiate a transaction
```/transaction/initiate```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_1_ID",
                "profileId": "5b58ff0d61189a287b1f9aed"
        }
}
```

##### Response
```
{
    "status": true,
    "transaction": {
        "primaryApproval": true,
        "primaryHandle": "user_1_profile_1_handle_usr1hndl",
        "primaryName": "user_1_profile_1_name_NEW_Social",
        "primaryProfileId": "5b58ff0d61189a287b1f9aed",
        "primaryUsersName": "New User",
        "primaryUser": "user_1_ID",
        "state": "PENDING",
        "secondaryApproval": false,
        "id": "5b5903ec61189a287b1f9af1"
    }
}
```

#### Complete a transaction
```secondaryApproval``` can be true or false. If tre, the ```profileId``` the user whishes to share must also be included

```/transaction/complete```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_2_ID",
                "transactionId": "5b5903ec61189a287b1f9af1",
                "secondaryApproval": "true",
                "profileId": "5b58ff7b61189a287b1f9aee"
        }
}
```

##### Response
```
{
    "status": true,
    "transaction": {
        "primaryApproval": true,
        "primaryHandle": "user_1_profile_1_handle_usr1hndl",
        "primaryName": "user_1_profile_1_name_NEW_Social",
        "primaryProfileId": "5b58ff0d61189a287b1f9aed",
        "primaryUsersName": "New User",
        "primaryUser": "user_1_ID",
        "secondaryApproval": true,
        "secondaryHandle": "user_2_profile_2_handle_usr2hndl",
        "secondaryName": "user_2_profile_2_name_Social",
        "secondaryProfileId": "5b58ff7b61189a287b1f9aee",
        "secondaryUsersName": "User",
        "secondaryUser": "user_2_ID",
        "state": "COMPLETE",
        "id": "5b5903ec61189a287b1f9af1"
    },
    "primaryProfile": {
        "handle": "user_1_profile_1_handle_usr1hndl",
        "profileName": "user_1_profile_1_name_NEW_Social",
        "usersName": "New User",
        "accounts": {
                1: {
                     "service": "Email",
                     "handle": "user1@gmail.com"
                },
                2: { 
                     "service": "Instagram",
                     "handle": "user_insta_handle"
                }
        }
    },
    "secondaryProfile": {
        "handle": "user_2_profile_2_handle_usr2hndl",
        "profileName": "user_2_profile_2_name_Social",
        "usersName": "User",
        "accounts": {
                1: {
                     "service": "Email",
                     "handle": "user1@gmail.com"
                },
                2: { 
                     "service": "Instagram",
                     "handle": "user_insta_handle"
                }
        }
    }
}
```

#### Get a transaction
```/transaction/read```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_2_ID",
                "transactionId": "5b5903ec61189a287b1f9af1"
        }
}
```

##### Response
```
{
    "status": true,
    "transaction": {
        "primaryApproval": true,
        "primaryHandle": "user_1_profile_1_handle_usr1hndl",
        "primaryName": "user_1_profile_1_name_Social",
        "primaryProfileId": "5b5dd88e15f24630a8258cb0",
        "primaryUsersName": "User",
        "primaryUser": "user_1_ID",
        "secondaryApproval": true,
        "secondaryHandle": "user_1_psrofile_1_handle_usr1hndl",
        "secondaryName": "user_1_profile_1_name_Social",
        "secondaryProfileId": "5b5dd8ea15f24630a8258cb3",
        "secondaryUsersName": "User",
        "secondaryUser": "user_2_ID",
        "state": "COMPLETE",
        "createdAt": "2018-07-29T15:09:58.695Z",
        "updatedAt": "2018-07-29T15:11:41.845Z",
        "id": "5b5903ec61189a287b1f9af1"
    },
    "primaryProfile": {
        "handle": "user_1_profile_1_handle_usr1hndl",
        "profileName": "user_1_profile_1_name_Social",
        "usersName": "User",
        "user": "user_1_ID",
        "accounts": {
            "Email": {
                "ranking": 1,
                "handle": "user1@gmail.com"
            },
            "instagram": {
                "ranking": 2,
                "handle": "user1_insta"
            }
        },
        "createdAt": "2018-07-29T15:09:02.056Z",
        "updatedAt": "2018-07-29T15:09:02.056Z"
    },
    "secondaryProfile": {
        "handle": "user_1_psrofile_1_handle_usr1hndl",
        "profileName": "user_1_profile_1_name_Social",
        "usersName": "User",
        "user": "user_2_ID",
        "accounts": {
            "Email": {
                "ranking": 1,
                "handle": "user1@gmail.com"
            },
            "instagram": {
                "ranking": 2,
                "handle": "user1_insta"
            }
        },
        "createdAt": "2018-07-29T15:10:34.687Z",
        "updatedAt": "2018-07-29T15:10:34.687Z"
    },
    "userIs": "SECONDARY"
        
}
```

### Get all of a user's transactions
```/transactions/read/all```
##### Request
```

{       "type": "POST",
        "headers": {
                "Content-Type": "application/json"    
        },
        "body": {
	        "id": "user_2_ID"
        }
}
```

##### Response
```
{
    "status": true,
    "transactions": [
        {
            "transaction": {
                "primaryApproval": true,
                "primaryHandle": "user_1_profile_1_handle_usr1hndl",
                "primaryName": "user_1_profile_1_name_Social",
                "primaryProfileId": "5b5dd88e15f24630a8258cb0",
                "primaryUsersName": "User",
                "primaryUser": "user_1_ID",
                "secondaryApproval": true,
                "secondaryHandle": "user_1_psrofile_1_handle_usr1hndl",
                "secondaryName": "user_1_profile_1_name_Social",
                "secondaryProfileId": "5b5dd8ea15f24630a8258cb3",
                "secondaryUsersName": "User",
                "secondaryUser": "user_2_ID",
                "state": "COMPLETE",
                "createdAt": "2018-07-29T15:09:58.695Z",
                "updatedAt": "2018-07-29T15:11:41.845Z",
                "id": "5b5dd8c615f24630a8258cb1"
            },
            "primaryProfile": {
                "handle": "user_1_profile_1_handle_usr1hndl",
                "profileName": "user_1_profile_1_name_Social",
                "usersName": "User",
                "user": "user_1_ID",
                "accounts": {
                    "Email": {
                        "ranking": 1,
                        "handle": "user1@gmail.com"
                    },
                    "instagram": {
                        "ranking": 2,
                        "handle": "user1_insta"
                    }
                },
                "createdAt": "2018-07-29T15:09:02.056Z",
                "updatedAt": "2018-07-29T15:09:02.056Z"
            },
            "secondaryProfile": {
                "handle": "user_1_psrofile_1_handle_usr1hndl",
                "profileName": "user_1_profile_1_name_Social",
                "usersName": "User",
                "user": "user_2_ID",
                "accounts": {
                    "Email": {
                        "ranking": 1,
                        "handle": "user1@gmail.com"
                    },
                    "instagram": {
                        "ranking": 2,
                        "handle": "user1_insta"
                    }
                },
                "createdAt": "2018-07-29T15:10:34.687Z",
                "updatedAt": "2018-07-29T15:10:34.687Z"
            },
            "userIs": "SECONDARY"
        }
    ]
}
```

