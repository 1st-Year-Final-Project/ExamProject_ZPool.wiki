The user login and registration is mostly managed by EF Core Identity.
There are various files and pages in the Area folder, that belong to Account management.

It will not be necessary to create an extra service for users. The service for users is called UserManager and is registered for dependency injection in Startup.cs, services.AddIdentity... It provides the APIs for managing user in a persistence store. 
That means for us, we can use it exactly like a service class we normally create ourselves and inject it into the page models.

For a deep dive, here is a (as I think) good and less technical description for the main functions:
https://codewithmukesh.com/blog/user-management-in-aspnet-core-mvc/

**Frequently used methods and properties:**

For the private instance field use a variable of type UserManager:

      private UserManager<AppUser> _userManager;

Dependency injection into the PageModel constructor:

      public YourPageModel(UserManager<AppUser> userManager,)
            {
                _userManager = userManager;
            }

Public property for a user object of type **AppUser** (our customized user class):

       public AppUser CurrentUser { get; set; }

To get the currently logged in user:

       AppUser user = await _userManager.GetUserAsync(User);

To get the only the Id of the currently logged in AppUser:

      int id = await _userManager.GetUserId(User)

To get another than the current user:

      var anotherUser = _userManager.Users.FirstOrDefault(u => u.Id == 1); //by Id, if you know

      // or for example by email address
      var yetAnotherUser = _userManager.Users.FirstOrDefault(u => u.Email == "user@email.dk");

To update a user after changing any properties:

      await _userManager.UpdateAsync(user);

All properties and methods of the user service class UserManager<TUser> can be found
in the Microsoft documentation of ASP.NET Core:<br>
https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.identity.usermanager-1?view=aspnetcore-5.0

A possible page model could look like this:

        public class ChangeUserDataModel: PageModel
        {
        // as usual private fields
        private readonly UserManager<AppUser> _userManager;
        
        // constructor with injected services: UserManager and DbContext and additional services like CarService/RideService etc.
        public ChangeUserDataModel(
            UserManager<AppUser> userManager,)
            {
                _userManager = userManager;
            }

        // type of our user is AppUser. Unfortunately it is not possible to use "User" 
        because in EF Core Identity it refers to the current user's identity
        public AppUser AppUser { get; set; }


        // OnGet initializes the user upon loading of the page
        public async Task<IActionResult> OnGet()
        {
            // as usual we can initialize the local public property with data from the storage
            AppUser = await _userManager.GetUserAsync(User);
            if (AppUser == null)
            {
                return NotFound($"Unable to load user with ID '{_userManager.GetUserId(User)}'.");
            }
           
            return Page();
        }
       }   


... to be continued