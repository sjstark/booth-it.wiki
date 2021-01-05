Routes that return an HTML page that the user can interact with.

## `/`
  * App entrypoint, unprotected
  * Navigation bar, with links to Login and Signup

## `/shows`
  * Main landing page after authentication, Protected
  * Has a list of active or upcoming public shows
  * Allows users to navigate to individual shows

## `/shows/<hashedId>`

  * A route to individual shows, Protected
  * `<hashedId>` Is used to prevent users from accessing private shows
  * Has a list view of all booths (or truncated list)
  * Allows users to navigate to individual booths

## `/shows/<hashedId>/booths/<hashedId>`

  * A route to the details page of a booth, Protected
  * `<hashedId>` Is used to prevent users from accessing private shows
  * Has sections with information about the company
  * Has demo section
  * Has live messages between guests and partner
