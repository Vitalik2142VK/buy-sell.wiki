# Util

## WorkWithImage

### Description
Saves, replaces, removes, and outputs an array of image bytes.

### Methods
Type of return value | Name and accepted arguments | Short description
-- | -- | --
String | saveAndGetStringImage(String directory, String name, MultipartFile image) | Save the new image
String | updateAndGetStringImage(String directory, String oldImage, MultipartFile image) | Update the image
byte[] | loadImage(String imagePath) | Loads an array of bytes by path and file name
void | removeImage(String imagePath) | Deletes the image of the path and file name
String | getExtensions(String fileName) | gets the file extension


## WorkImagePathAndUrl

### Description
Specifies the path to the image and the URL to get the image.

### Methods
Type of return value | Name and accepted arguments | Short description
-- | -- | --
String | getUserImagePath(String image) | Get the path to the image for [User](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user)
String | getUserImageUrl(String image) | Get the url to the image for [User](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#user)
String | getAdsImagePath(String image) | Get the path to the image for [Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce)
String | getAdsImageUrl(String image) | Get the url to the image for [Announce](https://github.com/Vitalik2142VK/example-for-graduate-work/wiki/Entities,-DTOs-and-Mappers#announce)
