# Application routes

## Abstract
|Routes | Action |
|  ---  |   ---  |
|`zest/login`|login|
|`zest/logout`|logout|
|`zest/home`|home|
|`zest/ressource_name`|show|
|`zest/ressource/create`|create|
|`zest/ressource_id/update`|update|
|`zest/ressource_id/delete`|delete|
|`zest/user/create`|new user|
|`zest/my`|user's ressources|

## Details
### `zest/login`
Login route, sends to the login page

### `zest/logout`
Logout route, sends to the home page

### `zest/home`
Home page

### `zest/ressource_name`
Shows a ressource and the corresponding shared calendar

### `zest/ressource/create`
Create a new ressource 

### `zest/ressource_id/update`
Update an exsiting ressource, same view as `zest/create`

### `zest/user/create`
Route for account creating.

### `zest/ressource/my`
Shows the ressources created by the current user (authentified user only)


