# Controllers

## `AnnounceController`

### ___Description___: 
Designed to work with ads.

### ___Dependencies___: 
[AnnounceService](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Controllers-and-services#announceserviceimpl)

### ___Methods:___


<details>
<summary>getAll</summary>

___View___: `getAll()`

___Description___: Returns all existing ads.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "count": 0,
  "results": [
    {
      "author": 0,
      "image": "string",
      "pk": 0,
      "price": 0,
      "title": "string"
    }
  ]
}
```
</details>


<details>
<summary>getAllOfUser</summary>

___View___: `getAllOfUser(UserAuth userDetails)`

___Description___: Returns all existing ads of the authorized user.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "count": 0,
  "results": [
    {
      "author": 0,
      "image": "string",
      "pk": 0,
      "price": 0,
      "title": "string"
    }
  ]
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.
</details>


<details>
<summary>add</summary>

___View___: `add(CreateOrUpdateAd properties,
                 MultipartFile image,
                 UserAuth userDetails)`

___Description___: Creates a new ad by an authorized user.

___Returned statuses and Json objects___: 
* 201 - Created. Json:
``` Json
{
  "author": 0,
  "image": "string",
  "pk": 0,
  "price": 0,
  "title": "string"
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.
</details>


<details>
<summary>get</summary>

___View___: `get(Integer id)`

___Description___: Provides information about the ad by the specified ID.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "pk": 0,
  "authorFirstName": "string",
  "authorLastName": "string",
  "description": "string",
  "email": "string",
  "image": "string",
  "phone": "string",
  "price": 0,
  "title": "string"
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist.
</details>


<details>
<summary>delete</summary>

___View___: `delete(Integer id,
                    UserAuth userDetails)`

___Description___: Deletes the ad by the specified ID.

___Returned statuses and Json objects___: 
* 204 - No Content.

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 403 - [UserNotAuthorAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#usernotauthorannounceexception) the user is not the author of the ad

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist.
</details>


<details>
<summary>updateInfo</summary>

___View___: `updateInfo(Integer id,
                        CreateOrUpdateAd property)`

___Description___: Updates the ad by the specified ID.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "author": 0,
  "image": "string",
  "pk": 0,
  "price": 0,
  "title": "string"
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 403 - [UserNotAuthorAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#usernotauthorannounceexception) the user is not the author of the ad

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist.
</details>


<details>
<summary>updateImage</summary>

___View___: `updateImage(Integer id,
                         MultipartFile image)`

___Description___: Updates the ad image by the specified ID.

___Returned statuses and Json objects___: 
* 200 - OK.
```
[
  "string"
]
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 403 - [UserNotAuthorAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#usernotauthorannounceexception) the user is not the author of the ad

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist.
</details>


<details>
<summary>getImage</summary>

___View___: `getImage(String nameImage)`

___Description___: Returns an array of bytes by the specified image name.

___Returned statuses and Json objects___: 
* 200 - OK.
</details>




## `AuthController`

### ___Description___: 
Designed to work with authorization, authentication and registration of new users.

### ___Dependencies___: 
[AuthServiceImpl](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Controllers-and-services#authserviceimpl)

### ___Methods:___


<details>
<summary>login</summary>

___View___: `login(Login login)`

___Description___: User authentication.

___Returned statuses and Json objects___: 
* 200 - OK.

* 401 - Unauthorized.
</details>


<details>
<summary>register</summary>

___View___: `register(Register register)`

___Description___: Registering a new user.

___Returned statuses and Json objects___: 
* 201 - Created.

* 400 - [UserExistException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#userexistexception) - the user with the specified email already exists
</details>




## `CommentController`

### ___Description___: 
Designed to work with comments left by users.

### ___Dependencies___: 
[CommentService](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Controllers-and-Services#commentserviceimpl)

### ___Methods:___


<details>
<summary>findAllAdComments</summary>

___View___: `findAllAdComments(Integer id)`

___Description___: Returns all comments of the ad specified by ID.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "count": 0,
  "results": [
    {
      "author": 0,
      "authorImage": "string",
      "authorFirstName": "string",
      "createdAt": 0,
      "pk": 0,
      "text": "string"
    }
  ]
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist.
</details>


<details>
<summary>createComment</summary>

___View___: `createComment(Integer id, CreateOrUpdateCommentDto createOrUpdateCommentDto, UserAuth userDetails)`

___Description___: Creates new comment of the ad specified by ID.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "author": 0,
  "authorImage": "string",
  "authorFirstName": "string",
  "createdAt": 0,
  "pk": 0,
  "text": "string"
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist.
</details>


<details>
<summary>deleteAdComment</summary>

___View___: `deleteAdComment(Integer adId, Integer commentId)`

___Description___: Delete an existing comment specified by ID.

___Returned statuses and Json objects___: 
* 204 - No content.

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 403 - [UserNotAuthorCommentException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#usernotauthorcommentexception) the user is not logged in.

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist. [NotFoundCommentException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundcommentexception) comment not found or not exist.
</details>


<details>
<summary>updateComment</summary>

___View___: `updateComment(Integer adId, Integer commentId, CreateOrUpdateCommentDto createOrUpdateCommentDto)`

___Description___: Update an existing comment specified by ID.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "author": 0,
  "authorImage": "string",
  "authorFirstName": "string",
  "createdAt": 0,
  "pk": 0,
  "text": "string"
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 403 - [UserNotAuthorCommentException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#usernotauthorcommentexception) the user is not logged in.

* 404 - [NotFoundAnnounceException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundannounceexception) ad not found or not exist. [NotFoundCommentException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfoundcommentexception) comment not found or not exist.
</details>




## `UserController`

### ___Description___: 
Designed to work with user data.

### ___Dependencies___: 
[UserService](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Controllers-and-Services#userserviceimpl)

### ___Methods:___


<details>
<summary>setPassword</summary>

___View___: `setPassword(NewPasswordUser newPassword, UserAuth userDetails)`

___Description___: Updates password user.

___Returned statuses and Json objects___: 
* 200 - OK. 

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.

* 403 - old password is incorrect.
</details>


<details>
<summary>getUser</summary>

___View___: `getUser(UserAuth userDetails)`

___Description___: Gets information about the current user.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "id": 0,
  "email": "string",
  "firstName": "string",
  "lastName": "string",
  "phone": "string",
  "role": "USER",
  "image": "string"
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.
</details>


<details>
<summary>putUser</summary>

___View___: `putUser(UserChangeDto userChange, UserAuth userDetails)`

___Description___: Updates information about the current user.

___Returned statuses and Json objects___: 
* 200 - OK. Json:
``` Json
{
  "firstName": "string",
  "lastName": "string",
  "phone": "+7(999)999-99-99"
}
```

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.
</details>


<details>
<summary>putUserImage</summary>

___View___: `putUserImage(MultipartFile image, UserAuth userDetails)`

___Description___: Updates image the current user.

___Returned statuses and Json objects___: 
* 200 - OK.

* 401 - [NotFoundUserException](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Exceptions#notfounduserexception) the user is not logged in.
</details>


<details>
<summary>getImage</summary>

___View___: `getImage(String nameImage)`

___Description___: Returns an array of bytes by the specified image name.

___Returned statuses and Json objects___: 
* 200 - OK.
</details>



<br>
<hr>
<hr>
<br>



#  Services

## `AnnounceServiceImpl`

___Description___: implementation of CRUD for ads, the administrator can delete or edit all ads, and users can only their own. Implements the `AnnounceService` interface

___Dependencies___: `AnnounceRepository`, `UserRepository`. `CommentRepository`. `AnnounceMapper`. `WorkImagePathAndUrl`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
[AnnouncesDtoOut](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcesdtoout) |  getAll() | the method returns all announces
[AnnouncesDtoOut](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcesdtoout) | getAllOfUser(UserAuth userDetails)|the method returns all user announces
[AnnounceDtoIn](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcedtoin) | get(Integer id)|the method returns announce by id
[AnnounceDtoOut](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcedtoout) | add([CreateOrUpdateAd](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#createorupdatead) properties, MultipartFile image, UserAuth userDetails)|the method add announce
void| delete(Integer announceId)|the method delete announce
[AnnounceDtoOut](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcedtoout) | updateInfo(Integer announceId, [CreateOrUpdateAd](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#createorupdatead) property)|the method update announce info
String| updateImage(Integer announceId, MultipartFile image)|the method update announce image
boolean| checkAuthor(Principal principal, int announceId) |the method checks the user
<br>
<hr>



## `AuthServiceImpl`

___Description___: New user registration and authentication. Implements the `AuthService` interface.

___Dependencies___: `UserAuthDetailsService`, `PasswordEncoder`. `UserRepository`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
boolean| login(String userName, String password)| user authentication
boolean| register([Register](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#register) register)| registering a new user
<br>
<hr>



## `CommentServiceImpl`

___Description___:  implementing CRUD for comments, the administrator can delete or edit all comments, and users can only edit their own. Implements the `CommentService` interface

___Dependencies___: `CommentRepository`, `AnnounceRepository`. `UserRepository`. `CommentMapper`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
[CommentsDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#commentsdto) | findAllAdComments(Integer adId)| searches for and returns a list of all comments to the ad by the ad id
[CommentDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#commentdto) | createComment(Integer id, [CreateOrUpdateCommentDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#createorupdatecommentdto) createOrUpdateComment, UserAuth userDetails)|creates a comment to the ad by the ad id
void| deleteAdComment(Integer adId, Integer commentId)| deletes the comment to the ad by the ad id and comment id
[CommentDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#commentdto) | updateComment(Integer adId, Integer commentId, [CreateOrUpdateCommentDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#createorupdatecommentdto) createOrUpdateCommentDto)|update the comment to the ad by the ad id and comment id
boolean| checkAuthor(Principal principal, int commentId, int adId)|checks the author of the ad
boolean| checkUserAuthorization(Principal principal)|checking user authorization
<br>
<hr>



## `UserServiceImpl`

___Description___: CRUD implementation for users. Implements the `UserService` interface

___Dependencies___: `UserRepository`, `UserMapper`. `PasswordEncoder`. `WorkImagePathAndUrl`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
boolean| changePassword(NewPasswordUser newPassword, UserAuth userDetails)|change the user's password
[UserDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#userdto) | getUserDto(UserAuth userDetails)|provides data about the current user
[UserChangeDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#userchangedto) | putUser(UserChangeDto userChange, UserAuth userDetails)|change data about the current user
void| putUserImage(MultipartFile image, UserAuth userDetails)|update the user's image
