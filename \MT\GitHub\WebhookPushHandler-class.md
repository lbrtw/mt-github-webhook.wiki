*Contains methods for reacting to `PUSH` events*

## Methods

* [validateSecretOrDie](%5CMT%5CGitHub%5CWebhookPushHandler%3A%3AvalidateSecretOrDie) : Terminates the request with a **403 Forbidden** if request is not secure
* [setGitHubCredentials](%5CMT%5CGitHub%5CWebhookPushHandler%3A%3AsetGitHubCredentials) : Sets username and password for communication with GitHub servers
* [forChangesInFolder](%5CMT%5CGitHub%5CWebhookPushHandler%3A%3AforChangesInFolder) : Filters changes by directory name
* [invokeWithArrayOfChanges](%5CMT%5CGitHub%5CWebhookPushHandler%3A%3AinvokeWithArrayOfChanges) : Invokes a callback function, passing all changes as an associative array
* [invokeForEachChange](%5CMT%5CGitHub%5CWebhookPushHandler%3A%3AinvokeForEachChange) : Invokes a callback function once for each change
* [listChanges](%5CMT%5CGitHub%5CWebhookPushHandler%3A%3AlistChanges) : Outputs a simple list of changes
* [pushChangesToFolder](%5CMT%5CGitHub%5CWebhookPushHandler%3A%3ApushChangesToFolder) : Pushes the changes to a local server directory.