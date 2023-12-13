# Controllers
<details>

<summary>AnnounceController</summary>

## `AnnounceController`

### ___Description___: 
Designed to work with ads.

### ___Dependencies___: 
[AnnounceService](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Documentation#announceserviceimpl)

### ___Methods:___


<details>
<summary>getAll</summary>

___View___: `getAll()`

___Description___: Returns all existing ads.

___Returned statuses and Json objects___: 
* 200 - is OK. Json:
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

___View___: `getAllOfUser(@AuthenticationPrincipal UserAuth userDetails)`

___Description___: Returns all existing ads of the authorized user.

___Returned statuses and Json objects___: 
* 200 - is OK. Json:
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

* 401 - `NotFoundUserException` if the user is not logged in.
</details>



</details>

***

#  Services
## `AnnounceServiceImpl`

___Description___: implementation of CRUD for ads, the administrator can delete or edit all ads, and users can only their own. Implements the `AnnounceService` interface

___Dependencies___: `AnnounceRepository`, `UserRepository`. `CommentRepository`. `AnnounceMapper`. `WorkImagePathAndUrl`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
AnnouncesDtoOut |  getAll() | the method returns all announces
AnnouncesDtoOut | getAllOfUser(UserAuth userDetails)|the method returns all user announces
AnnounceDtoIn | get(Integer id)|the method returns announce by id
AnnounceDtoOut| add(CreateOrUpdateAd properties, MultipartFile image, UserAuth userDetails)|the method add announce
void| delete(Integer announceId)|the method delete announce
AnnounceDtoOut| updateInfo(Integer announceId, CreateOrUpdateAd property)|the method update announce info
String| updateImage(Integer announceId, MultipartFile image)|the method update announce image
boolean| checkAuthor(Principal principal, int announceId) |the method checks the user

## `AuthServiceImpl`

___Description___: .

___Dependencies___: `UserAuthDetailsService`, `PasswordEncoder`. `UserRepository`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
boolean| login(String userName, String password)|
boolean| register(Register register)|

## `CommentServiceImpl`

___Description___: implementing CRUD for comments, the administrator can delete or edit all comments, and users can only edit their own.

___Dependencies___: `CommentRepository`, `AnnounceRepository`. `UserRepository`. `CommentMapper`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
CommentsDto| findAllAdComments(Integer adId)| searches for and returns a list of all comments to the ad by the ad id
CommentDto| createComment(Integer id, CreateOrUpdateCommentDto createOrUpdateComment, UserAuth userDetails)|creates a comment to the ad by the ad id
void| deleteAdComment(Integer adId, Integer commentId)| deletes the comment to the ad by the ad id and comment id
CommentDto| updateComment(Integer adId, Integer commentId, CreateOrUpdateCommentDto createOrUpdateCommentDto)|update the comment to the ad by the ad id and comment id
boolean| checkAuthor(Principal principal, int commentId, int adId)|checks the author of the ad
boolean| checkUserAuthorization(Principal principal)|checking user authorization

## `UserServiceImpl`

___Description___: CRUD implementation for users.

___Dependencies___: `UserRepository`, `UserMapper`. `PasswordEncoder`. `WorkImagePathAndUrl`

___Methods:___
Type of return value | Name and accepted arguments | Short description
-- | -- | --
boolean| changePassword(NewPasswordUser newPassword, UserAuth userDetails)|change the user's password
UserDto| getUserDto(UserAuth userDetails)|provides data about the current user
UserChangeDto| putUser(UserChangeDto userChange, UserAuth userDetails)|change data about the current user
void| putUserImage(MultipartFile image, UserAuth userDetails)|update the user's image


