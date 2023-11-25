# Announce

    private Integer id;

    @ManyToOne
    private User author;

    private String description;

    private String image;

    private int price;

    private String title;

# Comment

    private Integer id;

    @ManyToOne
    private User author;

    @ManyToOne
    private Announce ad;

    private long createdAt;
  
    private String text;

# User

    private Integer id;

    private String email;

    private String password;

    private String firstName;

    private String lastName;

    private String phone;

    private Role role;

    private String image;

