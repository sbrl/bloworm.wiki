This page contains information about Blow Worm's API. The best source for this information is at the top of `api.php` in the main repository though.

If you have any suggestions or questions, open an issue and I will be happy to help you.

Blow worm uses an `action` GET parameter, similar to MediaWiki's API. Nots that the actions are currently case sensitive. Here are the possible actions:

## login
Logs you in. Sets 2 cookies that you should retain upon success.

### Additional **POST** Parameters:
 * [required] username
 * [required] password

### Example Response


### Example
URL: `api.php?action=login`

POST body: `user=admin&password=pass`

## logout
Logs you out. Also clears the session token from the server's list of valid session tokens. Requires login.
### Example Response

### Example
URL: `api.php?action=logout`

## create
Create a new bookmark. Requires login.
### Additional **GET** Parameters
 * [required] url - The url of the page to add.
 * [optional] name - The name to give the bookmark.
 * [optional] faviconurl - The url to the favicon that should be associated with the bookmark. Usually this would be auto determined, but you can set it manually if you want.
 * [optional] tags - A comma separeted list of tags that should be added to the new bookmark.
### Example Response

### Examples
1. URL: `api.php?action=create&url=http%3A%2F%2Fgoogle.com%2F`
2. URL: `api.php?action=create&url=http%3A%2F%2Fstarbeamrainbowlabs.com%2F&name=Starbeamrainbowlabs&tags=Code,Tech, Developer's site`

## delete
Delete a bookmark. Requires Login.

### Additional **GET** Parameters
 * id - The id of the bookmark to delete.

### Example
URL: `api.php?action=delete&id=2e4207819682e200`


# Other actions (I haven't finished this page yet!)

	* update - update a bookmark's details
		* id
		* [optional] name
		* [optional] url
		* [optional] tags
		* [optional] faviconurl
	* stats - view your stats
	* search - search for bookmarks
		* query
		* [optional] limit
	* share - share bookmarks with others
		* tag - the tag to share
	* unshare - unshare a tag
		* tag - the tag to unshare
	* view - View a shared tag
		* tag - the tag to view
	* usermod - change user settings, like one's password
		* key - Possible values: password
		* value