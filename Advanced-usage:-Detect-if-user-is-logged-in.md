### Changing the display depending on whether the user is logged in 

If you want to display the application's index differently to non-logged-in users
and logged-in users, you can use `optionalUserAction`:

```scala
object Application extends Controller with Auth with AuthConfigImpl {

  // maybeUser is an instance of `Option[User]`.
  def index = optionalUserAction { maybeUser => request =>
    val user: User = maybeUser.getOrElse(GuestUser)
    Ok(html.index(user))
  }

}
```