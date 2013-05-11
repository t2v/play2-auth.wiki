### For action that doesn't require authorization

you can `AuthenticationElement` insted of `AuthElement` for authentication without authorization.

```scala
object Application extends Controller with AuthenticationElement with AuthConfigImpl {

  def index = StackAction { implicit request =>
    val user: User = loggedIn
    Ok(html.index(user))
  }

}
```
