# Application routes

## Abstract
|Routes | Action |
|  ---  |   ---  |
|`zest/login`|login|
|`zest/logout`|logout|
|`zest/home`|home|
|`zest/ressource_name`|show|
|`zest/ressource/my`|user's ressources|
|`zest/ressource/create`|create|
|`zest/ressource_id/update`|update|
|`zest/ressource_id/delete`|delete|
|`zest/user/create`|new user|
|`zest/user_id/update`|new user|


## Details
### `zest/login`
Login route, sends to the login page

### `zest/logout`
Logout route, sends to the home page

### `zest/home`
Home page

### `zest/ressource_name`
Shows a ressource and the corresponding shared calendar

### `zest/ressource/my`
Shows the ressources created by the current user (authentified user only)

### `zest/ressource/create`
Create a new ressource (authentified user only)

### `zest/ressource_id/update`
Update an exsiting ressource, same view as `zest/create` (ressource owner only)

### `zest/user/create`
Route for account creating.

### `zest/user_id/update`
Route for updating user profile (authentified user only)



