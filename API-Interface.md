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
    	        	"Email": "(1): user1@domain.com",
	         	"Instagram": "(2): user_1_insta",
		        "Snapchat": "(3): user_1_snap"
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
            "Email": "(1): user1@domain.com",
            "Instagram": "(2): user_1_insta",
            "Snapchat": "(3): user_1_snap"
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
            "Email": "(1): user1@domain.com",
            "Instagram": "(2): user_1_insta",
            "Snapchat": "(3): user_1_snap"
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
                "Email": "(1): user1@domain.com",
                "Instagram": "(2): user_1_insta",
                "Snapchat": "(3): user_1_snap"
            },
            "id": "5b58ff0d61189a287b1f9aed"
        },
        {
            "handle": "user_1_profile_2_handle_usr1hndl",
            "profileName": "user_1_profile_2_name_Social",
            "usersName": "New User",
            "user": "user_1_ID",
            "accounts": {
                "Email": "(1): user1@domain.com",
                "Instagram": "(2): user_1_insta",
                "Snapchat": "(3): user_1_snap"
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
                        "Email": "(1): user1@domain.com",
                        "Instagram": "(2): user_1_insta",
                        "Facebook": "(3): user_facebook_replaces_snap",
                        "New": "(4): new_account"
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
            "Email": "(1): user1@domain.com",
            "Instagram": "(2): user_1_insta",
            "Facebook": "(3): user_facebook_replaces_snap",
            "New": "(4): new_account"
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
        "state": "PENDING",
        "secondaryApproval": false,
        "id": "5b5903ec61189a287b1f9af1"
    }
}
```

#### Complete a transaction
```secondaryApproval``` can be tru or false. If tre, the ```profileId``` the user whishes to share must also be included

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
        "secondaryApproval": true,
        "secondaryHandle": "user_2_profile_2_handle_usr2hndl",
        "secondaryName": "user_2_profile_2_name_Social",
        "secondaryProfileId": "5b58ff7b61189a287b1f9aee",
        "secondaryUsersName": "User",
        "state": "COMPLETE",
        "id": "5b5903ec61189a287b1f9af1"
    },
    "primaryProfile": {
        "handle": "user_1_profile_1_handle_usr1hndl",
        "profileName": "user_1_profile_1_name_NEW_Social",
        "usersName": "New User",
        "accounts": {
            "Email": "(1): user1@domain.com",
            "Instagram": "(2): user_1_insta",
            "Facebook": "(3): user_facebook_replaces_snap",
            "New": "(4): new_account"
        }
    },
    "secondaryProfile": {
        "handle": "user_2_profile_2_handle_usr2hndl",
        "profileName": "user_2_profile_2_name_Social",
        "usersName": "User",
        "accounts": {
            "Email": "(1): user2@domain.com",
            "Instagram": "(2): user_2_insta",
            "Snapchat": "(3): user_2_snap"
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
        "primaryName": "user_1_profile_1_name_NEW_Social",
        "primaryProfileId": "5b58ff0d61189a287b1f9aed",
        "primaryUsersName": "New User",
        "secondaryApproval": true,
        "secondaryHandle": "user_2_profile_2_handle_usr2hndl",
        "secondaryName": "user_2_profile_2_name_Social",
        "secondaryProfileId": "5b58ff7b61189a287b1f9aee",
        "secondaryUsersName": "User",
        "state": "COMPLETE",
        "id": "5b5903ec61189a287b1f9af1"
    }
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
    "transaction": [
        {
            "primaryApproval": true,
            "primaryHandle": "user_1_profile_1_handle_usr1hndl",
            "primaryName": "user_1_profile_1_name_NEW_Social",
            "primaryProfileId": "5b58ff0d61189a287b1f9aed",
            "primaryUsersName": "New User",
            "secondaryApproval": true,
            "secondaryHandle": "user_2_profile_2_handle_usr2hndl",
            "secondaryName": "user_2_profile_2_name_Social",
            "secondaryProfileId": "5b58ff7b61189a287b1f9aee",
            "secondaryUsersName": "User",
            "state": "COMPLETE",
            "id": "5b5903ec61189a287b1f9af1"
        },
        {
            "primaryApproval": true,
            "primaryHandle": "user_1_profile_1_handle_usr1hndl",
            "primaryName": "user_1_profile_1_name_NEW_Social",
            "primaryProfileId": "5b58ff0d61189a287b1f9aed",
            "primaryUsersName": "New User",
            "secondaryApproval": true,
            "secondaryHandle": "user_2_profile_2_handle_usr2hndl",
            "secondaryName": "user_2_profile_2_name_Social",
            "secondaryProfileId": "5b58ff7b61189a287b1f9aee",
            "secondaryUsersName": "User",
            "state": "COMPLETE",
            "id": "5b5905fa61189a287b1f9af2"
        },
        {
            "primaryApproval": true,
            "primaryHandle": "user_2_profile_2_handle_usr2hndl",
            "primaryName": "user_2_profile_2_name_Social",
            "primaryProfileId": "5b58ff7b61189a287b1f9aee",
            "primaryUsersName": "User",
            "secondaryApproval": false,
            "state": "PENDING",
            "id": "5b59061161189a287b1f9af3"
        }
    ]
}
```

