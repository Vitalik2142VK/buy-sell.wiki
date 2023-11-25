# Announce
## AnnounceDtoIn

    @Schema(description = "ad id")
    private int pk;

    @Schema(description = "name of the ad author")
    private String authorFirstName;

    @Schema(description = "last name of the ad author")
    private String authorLastName;

    @Schema(description = "description of the ad")
    private String description;

    @Schema(description = "login of the ad author")
    private String email;

    @Schema(description = "link to the ad image")
    private String image;

    @Schema(description = "phone number of the ad author")
    private String phone;

    @Schema(description = "ad price")
    private int price;

    @Schema(description = "ad title")
    private String title;

## AnnounceDtoOut

    @Schema(description = "id of the ad author")
    private int author;

    @Schema(description = "link to the ad image")
    private String image;

    @Schema(description = "ad id")
    private int pk;

    @Schema(description = "ad price")
    private int price;

    @Schema(description = "ad title")
    private String title;

## AnnouncesDtoOut
    @Schema(description = "total number of ads")
    private int count;

    @Schema(description = "list of all ads")
    private List<AnnounceDtoOut> results;

## CreateOrUpdateAd
    @Schema(description = "ad title", minLength = 4, maxLength = 32)
    private String title;

    @Schema(description = "ad price", minimum = "0", maximum = "10000000")
    private int price;

    @Schema(description = "description of the ad", minLength = 8, maxLength = 64)
    private String description;

# Comment
## CommentDto
    @Schema(description = "id of the ad author")
    private int author;

    @Schema(description = "link to the comment author's avatar")
    private String authorImage;

    @Schema(description = "Name of the comment creator")
    private String authorFirstName;

    @Schema(description = "date and time of comment creation in milliseconds  00:00:00 01.01.1970")
    private long createdAt;

    @Schema(description = "comment id")
    private int pk;

    @Schema(description = "comment text")
    private String text;
## CommentsDto
    @Schema(description = "total number of comments")
    private int count;

    @Schema(description = "list of all comments")
    private List<CommentDto> results;

## CreateOrUpdateCommentDto
    @Schema(description = "comment text", minimum = "8", maximum = "64", example = "comment text")
    private String text;

# User
## Login
    @Schema(description = "login", minLength = 8, maxLength = 32)
    private String username;

    @Schema(description = "password", minLength = 8, maxLength = 16)
    private String password;

## Register
    @Schema(description = "login", minLength = 4, maxLength = 32)
    private String username;

    @Schema(description = "password", minLength = 8, maxLength = 16)
    private String password;

    @Schema(description = "username", minLength = 2, maxLength = 16)
    private String firstName;

    @Schema(description = "user's last name", minLength = 2, maxLength = 16)
    private String lastName;

    @Schema(description = "user's phone number"
    private String phone;

    @Schema(description = "user role")
    private Role role;
## Role
   USER
   ADMIN
