# Known Issues

### Adding Prescription
In order to insert a new prescription to the `med_table`, the `user_id` must be specified as it is a foreign key which specified the user that prescription will be applied to. While I tried to GET the `user_id` and initialise it automatically within TypeScript, I was unable to POST it to the database without being undefined. However, I was able to retrieve the correct `user_id` for the current session in the HTML form, thus, for the time being, I made a workaround that the user confirms their ID in a `select` input. This allows the correct `user_id` be sent along with the prescription form.

### Session
If the user quits the app without logging out, the app doesn't open the user profile on launch.

### Mobile Data
When connecting to the database via mobile data, there appears to be an issue in retrieving modified data per session. However, the changes appear when the app is restarted.

### Edit/Delete
On some occasions after using various parts of the app, the edit and delete functions don't work until the user logs out of the app and logs back in. This may be due to the `username` parameter not being passed correctly during certain page pushes, which is required for the edit and delete functions to execute.