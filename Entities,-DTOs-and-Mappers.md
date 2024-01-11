# Entity
## User

### Description
Stores user data received from the database.

### Fields
<details>
<summary>fields</summary>

`Integer id` - unique ID user

`String email` - unique email user

`String password` - hashed password

`String firstName`

`String lastName`

`String phone`

`Role role` - roles: ADMIN, USER

`String image` - the name of the user's image file

</details>


## Announce

### Description
Stores ad data obtained from the database.

### Fields
<details>
<summary>fields</summary>

`Integer id` - unique ID ad

`User author` - the author of the current ad

`String description` - product description in the ad

`String image` - the name of the announces image file

`int price` - product price in the ad

`String title` - product name in the ad

</details>


## Comment

### Description
Stores data about user comments of ad received from the database.

### Fields
<details>
<summary>fields</summary>

`Integer id` - unique ID comment

`User author` - the author of the current comment

`Announce ad` - the announcement to which this comment was made

`long createdAt` - time to create a comment in milliseconds

`String text` - the text of the comment

</details>




<br>



# DTO
## Auth

### Login
___Description:___
Accepts data from JSON for user authentication.

___Information:___
<details>
<summary>fields</summary>

`String username`

`String password`

</details>


<details>
<summary>Json</summary>

```json
{
  "password": "string",
  "username": "string"
}
```

</details>


### Register
___Description:___
Accepts data from JSON to register a new user.

___Information:___
<details>
<summary>fields</summary>

`String username`

`String password`

`String firstName`

`String lastName`

`String phone`

`Role role`

</details>


<details>
<summary>Json</summary>

```json
{
  "username": "string",
  "password": "string",
  "firstName": "string",
  "lastName": "string",
  "phone": "+7(999)999-00-00",
  "role": "USER"
}
```

</details>




## User

### NewPasswordUser
___Description:___
Accepts data from JSON to change the user's password.

___Information:___
<details>
<summary>fields</summary>

`String currentPassword`

`String newPassword`

</details>


<details>
<summary>Json</summary>

```json
{
  "currentPassword": "string",
  "newPassword": "string"
}
```

</details>


### UserChangeDto
___Description:___
Accepts data from JSON to update user data.

___Information:___
<details>
<summary>fields</summary>

`String currentPassword`

`String newPassword`

`String phone`

</details>


<details>
<summary>Json</summary>

```json
{
  "firstName": "string",
  "lastName": "string",
  "phone": "+7(999)999-00-00"
}
```

</details>


### UserDto
___Description:___
The received data is transmitted to JSON for user data output.

___Information:___
<details>
<summary>fields</summary>

`int id`

`String email`

`String firstName`

`String lastName`

`String phone`

`Role role`

`String image`

</details>


<details>
<summary>Json</summary>

```json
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

</details>


## Announce

### AnnounceDtoIn
___Description:___
The received data is transferred to JSON format to display data about the ad when it is opened.

___Information:___
<details>
<summary>fields</summary>

`int pk` - ad ID

`String authorFirstName`

`String authorLastName`

`String description`

`String email`

`String image`

`String phone`

`int price`

`String title`

</details>


<details>
<summary>Json</summary>

```json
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

</details>


### AnnounceDtoOut
___Description:___
The received data is transferred to the JSON format to display some of the ad data and is used by the [AnnouncesDtoOut](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcesdtoout) to display information from several ads.

___Information:___
<details>
<summary>fields</summary>

`int author` - ID user author ad

`String image`

`int pk` - ID ad

`int price`

`String title`

</details>


<details>
<summary>Json</summary>

```json
{
  "author": 0,
  "image": "string",
  "pk": 0,
  "price": 0,
  "title": "string"
}
```

</details>


### AnnouncesDtoOut
___Description:___
The received data is transmitted in JSON format to display the list of ads.

___Information:___
<details>
<summary>fields</summary>

`int count` - the number of ads in the list

`List<AnnounceDtoOut> results` - list of ads

</details>


<details>
<summary>Json</summary>

```json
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


### CreateOrUpdateAd
___Description:___
Accepts data from JSON to update or create an ad.

___Information:___
<details>
<summary>fields</summary>

`String title`

`int price`

`String description`

</details>


<details>
<summary>Json</summary>

```json
{
  "title": "string",
  "price": 1000,
  "description": "string"
}
```

</details>


## Comment

### CommentDto
___Description:___
The received data is transferred to JSON format to display data about the comment and is used by the [CommentsDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#commentsdto) to display all comments of the ad.

___Information:___
<details>
<summary>fields</summary>

`int author` - user ID

`String authorImage` - names of the user's image

`String authorFirstName`

`long createdAt`- date and time of comment creation in milliseconds

`int pk` - comment ID

`String text` - the text of the comment

</details>


<details>
<summary>Json</summary>

```json
{
  "author": 0,
  "image": "string",
  "createdAt": 10000",
  "pk": 0,
  "price": 0,
  "title": "string"
}
```

</details>


### CommentsDto
___Description:___
The received data is transmitted in JSON format to display all the comments of the ad.

___Information:___
<details>
<summary>fields</summary>

`int count` - the number of comments on the ad

`List<CommentDto> results` - list of comments

</details>


<details>
<summary>Json</summary>

```json
{
  "count": 0,
  "results": [
    {
      "author": 0,
      "image": "string",
      "createdAt": 10000",
      "pk": 0,
      "price": 0,
      "title": "string"
    }
  ]
}
```

</details>


### CreateOrUpdateCommentDto
___Description:___
Accepts data from JSON to update or create a comment.

___Information:___
<details>
<summary>fields</summary>

`String text` - the text of the comment

</details>


<details>
<summary>Json</summary>

```json
{
  "text": "string"
}
```

</details>



<br>



# Mapper

## UserMapper

### Description
Converts from entity [User](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user) to [DTO](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user-1) and back.

### Methods
Type of return value | Name and accepted arguments | Short description
-- | -- | --
[UserDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#userdto) | mapToUserDto([User](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user) user) | Converts User unto UserDto
[User](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user) | mapToUserForUserChangeDto([UserChangeDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#userchangedto) dto, User user) | Updates User from
UserChangeDto


## AnnounceMapper

### Description
Converts from entity [Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce) to [DTO](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce-1) and back.

### Methods
Type of return value | Name and accepted arguments | Short description
-- | -- | --
[AnnounceDtoOut](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcedtoout) | toDTO([Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce) announce) | Converts Announce into AnnounceDtoOut
[AnnounceDtoIn](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcedtoin) | toDtoIn([Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce) announce, [User](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user) user) | Converts Announce into AnnounceDtoIn
[Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce) | toAnnounce([CreateOrUpdateAd](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#createorupdatead) properties, [Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce) announce) | Update Announce from CreateOrUpdateAd
[Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce) | toAnnounce([CreateOrUpdateAd](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#createorupdatead) properties, [User](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user) user, String work) | Creates Announce from CreateOrUpdateAd. String work - it's name of the image
[AnnouncesDtoOut](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announcesdtoout) | announceListToAnnounceDtoOutList(List<[Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce)> announces) | Converts List<Announce> into AnnouncesDtoOut


## CommentMapper

### Description
Converts from entity [Comment](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#comment) to [DTO](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#comment-1) and back.

### Methods
Type of return value | Name and accepted arguments | Short description
-- | -- | --
[CommentDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#commentdto) | mapToCommentDto([Comment](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#comment) comment) | Converts Comment into CommentDto
[Comment](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#comment) | mapToNewComment([CreateOrUpdateCommentDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#createorupdatecommentdto) commentDto) | Creates Comment from CreateOrUpdateCommentDto
[CommentsDto](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#commentsdto) | commentListToCommentDtoList(List<[Comment](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#comment)> comments) | Converts List<Comment> into CommentsDto
