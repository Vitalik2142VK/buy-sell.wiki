#  Services
## `AnnounceServiceImpl`

___Description___: implementation of CRUD for ads, the administrator can delete or edit all ads, and users can only their own.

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


