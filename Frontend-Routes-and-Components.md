## When Logged Out 
* `/` 
  * `Splash`
* `/signup`
  * `SignupForm`
* `/login` 
  * `LoginForm`

## When Logged In 
* `/feed`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
      * `CommentForm` 
* `/network`
  * `NotConnectedIndex`
    * `NotConnectedIndexItem`
* `/users/:user_id`
  * `ExperienceIndex`
    * `ExperienceForm`
    * `ExperienceIndexItem` 
  * `EducationIndex`
    * `EducationIndexItem` 
  * `ConnectionIndex`
    * `ConnectionIndexItem`