This page will contain a list of all the possible error codes that blow worm might throw at you, along with a description of what went wrong.

Error codes are useful for several reasons:

1. You can look up the error code to find out more information here.
2. People working on the code can pinpoint which part of the code threw the error (each error code is only thrown from one place in the code, except when handling logins).
3. Other users who don't read error messages can give you the error code so you can lookup what went wrong yourself.

Error Code Ranges
-----------------

Range    | Capacity | Category
--------:|---------:|--------------
0        | 1        | Reserved
1-99     | 98       | Legacy error codes
100-199  | 99       | Login issues
120-149  | 29       | Login issues -> Client side
150-179  | 29       | Login issues -> Server side
300-399  | 99       | Setup issues
400-699  | 299      | Parameter issues
420-499  | 79       | Parameter issues -> Not logged in action
500-579  | 79       | Parameter issues -> Logged in action
580-659  | 79       | Parameter issues -> Administrator action
700-799  | 99       | File Access / Permission issues

Error Codes
-----------

Code | Description               
----:|--------------------------------
 0   | A general error has occurred. Only thrown when the error code has not explicitly been set. Please open an issue if you find this kind of error.
121  | The server couldn't find your session cookie in the cookie(s) you sent.
122  | The server couldn't find your username in the cookie(s) you sent. You _could_ already be logged out.
123  | Your session expired. Please try logging in again.
124  | You need to be logged in to perform that action. Please try logging in.
125  | You need to be logged in to perform that administrator action. Please try logging in.
126  | You must be an administrator to perform that action. Please log out and then log in again with an administrator account.
127  | The server couldn't log you out because either your username or (most likely) your session key was/were invalid.
128  | The user's username or password was incorrect.
129  | You tried to log in while already logged in. Log out first and then try to log in again.
130  | You typed your password incorrectly when trying to change your password.
151  | You can't create a new account with that name because that username already exists.
301  | Blow Worm failed to create a directory during the initial setup. You may have given PHP insufficient permissions to the folder used for installation.
302  | Blow Worm failed to create a file during the initial setup. You may have given PHP insufficient permissions to the folder used for installation.
303  | An unknown entry was found in the initial setup instructions. This is a bug. Please open an issue in the bug tracker.
401  | The action you specified was not recognised.
402  | The `action` GET parameter contains non alphabetic characters.
421  | Either the user or pass `POST` parameters were not passed to the `api.php`. This usually means that the user forgot to enter their username or password.
501  | You did not specify a url via the `url` GET parameter to add when using the `create` action.
502  | You didn't specify the `id` GET parameter in your `update` request.
504  | You didn't specify an `id` to delete through the `id` GET parameter on your `delete` request.
505  | You didn't specify the `tags` GET parameter in your `share` request.
506  | You didn't specify the `tags` GET parameter in your `unshare` request.
507  | No `key` was specified when using the `usermod` action.
508  | No `value` was specified when using the `usermod` action.
509  | You didn't specify your old password while trying to change it to a new one.
510  | You specified a user setting key that could be found while trying to change your personal settings.
511  | To regenerate your public api key, you need to set the POST parameter `value` to `yes`.
512  | One or more ids you specified couldn't be found. Emitted by the `delete` action.
520  | The `url` you specified for the favicon was invalid.
521  | The server found that a url you specified was invalid while trying to follow redirects.
530  | You sent a request with a type other than POST or PUT to the import action.
531  | You didn't specify the content-length header when importing data.
532  | You tried to send too much data to the server when importing stuff. This import will need to be done manually.
533  | You sent some invalid data to the server when importing stuff. Data should be valid gzipped JSON.
534  | The JSON you sent when importing something was invalid.
581  | No username was specified for the new account. The correct GET parameter is `newusername`.
582  | User account creation failed: Potentially dangerous characters were found in the new username.
701  | Bloworm failed to save some json to a file.
702  | Bloworm failed to create a backup of some file or other.
703  | Bloworm failed to read in the hash of the user's password. This could either be a permissions issue, or that the file doesn't exist. If the file doesn't exist, you will need to repair this manually.
704  | Bloworm failed to save a file whilst generating a file / folder tree.
705  | Bloworm failed to set the permissions on a file it was creating.
706  | Bloworm failed to create a directory whilst generating a file / folder tree.
707  | Bloworm encountered an unknown file / folder tree type. This is a bug. Please open an issue or send me an email.
710  | Bloworm failed to fetch the headers from a url while attempting to find it's associated favicon. 
711  | Bloworm failed to download a url while trying to locate it's associated favicon.
712  | Bloworm failed to fetch the headers from a url while finding a webpage's title.
713  | Bloworm failed to download a url while finding a webpage's title.
714  | Bloworm failed to fetch the headers a url while following redirects.