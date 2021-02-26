# Application routes

## Abstract
|Routes | Action |
|  ---  |   ---  |
|`zest/login`|login|
|`zest/logout`|logout|
|`zest/home`|home|
|`zest/ressource_name`|show|
|`zest/create`|create|
|`zest/update`|update|
|`zest/delete`|delete|
|`zest/create_account`|new user|
|`zest/my`|user's ressources|

## Details
### `zest/login`
Login route, sends to the login page

### `zest/logout`
Logout route, sends to the home page

### `zest/home`
Home page

### `zest/ressource_id`
Shows a ressource and the corresponding shared calendar

### `zest/create`
Create a new ressource 

### `zest/update`
Update an exsiting ressource, same view as `zest/create`

### `zest/create_account`
Route for account creating.

### `zest/my`
Shows the ressources created by the current user (authentified user only)


