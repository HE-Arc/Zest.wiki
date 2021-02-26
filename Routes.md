# Application routes

## Abstract
|Routes | Action |
|  ---  |   ---  |
|`zest/login`|login|
|`zest/logout`|logout|
|`zest/home`|home|
|`zest/ressource/id`|show|
|`zest/ressource/my`|user's ressources|
|`zest/ressource/create`|create ressource|
|`zest/ressource/id/update`|update ressource|
|`zest/ressource/id/delete`|delete ressource|
|`zest/user/create`|create user|
|`zest/user/id/update`|update user|


## Details
### `zest/login`
Login route, sends to the login page

### `zest/logout`
Logout route, sends to the home page

### `zest/home`
Home page

### `zest/ressource/id`
Shows a ressource and the corresponding shared calendar

### `zest/ressource/my`
Shows the ressources created by the current user (authentified user only)

### `zest/ressource/create`
Create a new ressource (authentified user only)

### `zest/ressource/id/update`
Update an exsiting ressource, same view as `zest/create` (ressource owner only)

### `zest/ressource/id/delete`
Delete an existing ressource (ressource owner only)

### `zest/user/create`
Route for account creating.

### `zest/user/id/update`
Route for updating user profile (authentified user only)



