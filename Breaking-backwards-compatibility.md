This library is still under heavy development, so some changes will break backwards compatibility (BC).
We try to keep breaking changes to a minimum, but also try to create the best solution for any given situation.

Here is a list of BC breaking changes in each version.

## [0.45.0][0.45.0-changelog]

### Remove deprecated methods
**Before**:
```php
Telegram::getBotName();
Entity::getBotName();
Telegram::unsetWebhook();
```

**After**:
```php
Telegram::getBotUsername();
Entity::getBotUsername();
Telegram::deleteWebhook();
```

### Chats params array
`Request::sendToActiveChats` and `DB::selectChats` now accept parameters as an options array and allow selecting of channels.

**Before**: Parameters to limit selection were all passed individually.
```php
$results = DB::selectChats(
    true, // Select groups
    true, // Select supergroups
    true, // Select users
    null, // 'yyyy-mm-dd hh:mm:ss' date range from
    null, // 'yyyy-mm-dd hh:mm:ss' date range to
    null, // Specific chat_id to select
    null  // Text to search in user/group name
);

$results = Request::sendToActiveChats(
    'sendMessage',     // Callback function to execute (see Request.php methods)
    ['text' => $text], // Param to evaluate the request
    true,              // Send to groups
    true,              // Send to supergroups
    true,              // Send to users
);
```

**After**: Parameters to limit selection now gets passed as an associative array.
```php
$results = DB::selectChats([
    'groups'      => true,
    'supergroups' => true,
    'channels'    => true,
    'users'       => true,
    'date_from'   => null,
    'date_to'     => null,
    'chat_id'     => null,
    'text'        => null,
]);

$results = Request::sendToActiveChats(
    'sendMessage',     // Callback function to execute (see Request.php methods)
    ['text' => $text], // Param to evaluate the request
    [
        'groups'      => true,
        'supergroups' => true,
        'channels'    => false,
        'users'       => true,
    ]
);
```

### Up-/Download directories
The upload and download directories are not set any more by default and must be set manually in the hook file.
```php
$telegram->setUploadPath('/path/to/uploads');
$telegram->setDownloadPath('/path/to/downloads');
```

## [0.44.0][0.44.0-changelog]
### [`$update->getUpdateContent()`](https://github.com/php-telegram-bot/core/blob/0.44.0/src/Entities/Update.php#L78)
**Before**: Returned an array containing the update content.
```php
$m   = $update->getUpdateContent();
$mid = $m['message']['message_id'];
$cid = $m['message']['chat']['id'];
$uid = $m['from']['id'];
```
**Now**: Correctly returns the Entity of the update content.
```php
$m   = $update->getUpdateContent();
$mid = $m->getMessage()->getMessageId();
$cid = $m->getMessage()->getChat()->getId();
$uid = $m->getFrom()->getId();
```

[0.45.0-changelog]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0450---2017-06-25
[0.44.0-changelog]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0440---2017-04-25