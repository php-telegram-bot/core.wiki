This library is still under heavy development, so some changes will break backwards compatibility (BC).
We try to keep breaking changes to a minimum, but also try to create the best solution for any given situation.

Here is a list of BC breaking changes in each version.

## [Unreleased]

### Minimum PHP 8.1

The minimum PHP requirement is now 8.1, make sure your code is updated accordingly.

### "user" to "users"

- Renamed the class `KeyboardButtonRequestUser` to `KeyboardButtonRequestUsers`.
- Renamed the field `request_user` to `request_users` in `KeyboardButton`.
- Renamed DB field `message.user_shared` to `message.users_shared`.


## [0.80.0]

### Commands with Underscores
Uppercase letters in command files and classes get separated by underscores when calling the command.
Be aware of this change if you have any classes with multiple uppercase letters.

*Before:*
`FooBarCommand` handles the `/foobar` command.

*After:*
`FooBarCommand` handles the `/foo_bar` command.

## [0.75.0]

### Removed deprecated ChatActions
The `ChatAction::RECORD_AUDIO` and `ChatAction::UPLOAD_AUDIO` constants were deprecated a while now and got removed with this update.

Please use `ChatAction::RECORD_VOICE` and `ChatAction::UPLOAD_VOICE` instead.

## [0.74.0]

### ChatMember Subentities

The `ChatMember` entity has been split up into individual subentities.

*Before:*

```php
use Longman\TelegramBot\Entities\ChatMember;

$chat_member = Request::getChatMember([
    'chat_id' => $chat_id,
    'user_id' => $user_id,
])->getResult();

$owner_or_admin = false;
if ($chat_member instanceof ChatMember) {
    $owner_or_admin = in_array($chat_member->getStatus(), ['creator', 'administrator'], true);
}
```

*Now:*

You could still use the old way, you'll need to update the `use` statement for the `ChatMember` entity though:
```php
use Longman\TelegramBot\Entities\ChatMember\ChatMember;
```

New way using the subentities:
```php
use Longman\TelegramBot\Entities\ChatMember\ChatMemberAdministrator;
use Longman\TelegramBot\Entities\ChatMember\ChatMemberOwner;

$chat_member = Request::getChatMember([
    'chat_id' => $chat_id,
    'user_id' => $user_id,
])->getResult();

$owner_or_admin = $chat_member instanceof ChatMemberOwner
    || $chat_member instanceof ChatMemberAdministrator;
```

## [0.70.0]

### Minimum PHP 7.3

The minimum PHP requirement is now 7.3 and works with PHP 8.0 too.

With PHP 7.3 comes strict typing for properties, methods parameters, return values, etc.

You may need to update your code to reflect this change and make sure that all types are passed and handled correctly.

## [0.63.0]

### Static method `Entity::escapeMarkdown`

Make the `Entity::escapeMarkdown` method `static`, to not require an explicit `Entity` object.

*Before:*

```php
// Any object of type `Entity`.
$message = $this->getMessage();
$escaped_markdown = $message->escapeMarkdown('*This* is _not_ bold');
```

*Now:*

```php
use Longman\TelegramBot\Entities\Entity;
$escaped_markdown = Entity::escapeMarkdown('*This* is _not_ bold');
```

## [0.61.0]

### Remove Monolog from core

To make the core library adhere to [PSR-3] for logging, Monolog has been removed and must now be added manually if desired. *(Or any other [PSR-3 provider])*

*Before:*

```php
use Longman\TelegramBot\TelegramLog;
...
TelegramLog::initDebugLog('/path/to/debug_log_file');
TelegramLog::initErrorLog('/path/to/error_log_file');
TelegramLog::initUpdateLog('/path/to/updates_log_file');
...
```

*Now:*

Install Monolog with Composer: `composer require monolog/monolog`

Replace the old logger initialisation with the following:
```php
use Longman\TelegramBot\TelegramLog;
use Monolog\Formatter\LineFormatter;
use Monolog\Handler\StreamHandler;
use Monolog\Logger;
...
TelegramLog::initialize(
    // Main logger that handles all 'debug' and 'error' logs.
    new Logger('telegram_bot', [
        (new StreamHandler('/path/to/debug_log_file', Logger::DEBUG))->setFormatter(new LineFormatter(null, null, true)),
        (new StreamHandler('/path/to/error_log_file', Logger::ERROR))->setFormatter(new LineFormatter(null, null, true)),
    ]),
    // Updates logger for raw updates.
    new Logger('telegram_bot_updates', [
        (new StreamHandler('path/to/updates_log_file', Logger::INFO))->setFormatter(new LineFormatter('%message%' . PHP_EOL)),
    ])
);
...
```

## [0.58.0]

### `StartCommand` is now a `UserCommand`

The `/start` command is now a `UserCommand`, not a `SystemCommand` any more.

(Both still work, but start using the `UserCommand`!)

*Before:*
```php
class StartCommand extends SystemCommand
```

*Now:*
```php
class StartCommand extends UserCommand
```

### Return value of empty Entity properties

Entity properties that contain empty arrays now return an empty array instead of `null`.

*Before:*
```php
// With no entities in the message.
$message->getEntities(); // null
```

*Now:*
```php
// With no entities in the message.
$message->getEntities(); // []
```

## [0.55.0]

### Move `Animation` out of `Games` namespace

The `Animation` entity has moved directly into the `Entities` namespace.

*Before:*
```php
namespace Longman\TelegramBot\Entities\Games;
```

*Now:*
```php
namespace Longman\TelegramBot\Entities;
```

## [0.54.0]

### Rename constants

The following constants have been renamed
- `BASE_PATH` -> `TB_BASE_PATH`
- `BASE_COMMANDS_PATH` -> `TB_BASE_COMMANDS_PATH`

## [0.50.0]

### `Message::getCommand()` return value

If message is not a command, `null` is returned instead of `false`.

*Before:*
```php
// Text: "testing"
$message->getCommand(); // returns false
```

*Now:*
```php
// Text: "testing"
$message->getCommand(); // returns null
```

## [0.48.0]

### Correct `printError`

`ServerResponse->printError` method now prints by default and returns by setting `$return` parameter, similar to `print_r` function.

*Before:*
```php
$response->printError();     // returns error
```

*Now:*
```php
$response->printError();     // prints error, returns true
$response->printError(true); // returns error
```

## [0.47.0]

### Private-only Admin Commands

Admin commands get the `$private_only` parameter set by default, making them work only in private chats. ([#580])

If you have any admin command(s) that should be accessible in a public chat, you must manually add `protected $private_only = false;` to your command(s).

## [0.46.0]

### `Request` class refactor

Some `Request::` methods that allow sending of files have been changed. As such, these methods no longer take an extra parameter that specifies the path to the file, but instead expect it to be part of the passed `$data` parameter.

Methods in question: `sendPhoto`, `sendAudio`, `sendDocument`, `sendSticker`, `sendVideo`, `sendVoice`, `sendVideoNote`.

*Before:*
```php
$data = [
  'chat_id' => 123,
];
Request::sendPhoto($data, '/path/to/pic.jpg');
```

*Now:*
```php
// For remote file paths.
$data = [
  'chat_id' => 123,
  'photo'   => 'https://example.com/path/to/pic.jpg',
];
Request::sendPhoto($data);
```
or
```php
// For local file paths.
$data = [
  'chat_id' => 123,
  'photo'   => Request::encodeFile('/path/to/pic.jpg'),
];
Request::sendPhoto($data);
```

Request::setWebhook now without special handling!

*Before:*
```php
Request::setWebhook($url, $data = []);
```

*Now:*
```php
Request::setWebhook($data);
```

## [0.45.0]

### Remove deprecated methods

**Before**:
```php
Telegram::getBotName();
Entity::getBotName();
Telegram::unsetWebhook();
```

**Now**:
```php
Telegram::getBotUsername();
Entity::getBotUsername();
Telegram::deleteWebhook();
```

### Chats params array

`Request::sendToActiveChats` and `DB::selectChats` now accept parameters as an options array and allow selecting of channels.

*Before*: Parameters to limit selection were all passed individually.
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

*Now*: Parameters to limit selection now gets passed as an associative array.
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

## [0.44.0]

### [`$update->getUpdateContent()`](https://github.com/php-telegram-bot/core/blob/0.44.0/src/Entities/Update.php#L78)

*Before*: Returned an array containing the update content.
```php
$m   = $update->getUpdateContent();
$mid = $m['message']['message_id'];
$cid = $m['message']['chat']['id'];
$uid = $m['from']['id'];
```

*Now*: Correctly returns the Entity of the update content.
```php
$m   = $update->getUpdateContent();
$mid = $m->getMessage()->getMessageId();
$cid = $m->getMessage()->getChat()->getId();
$uid = $m->getFrom()->getId();
```

[Unreleased]: https://github.com/php-telegram-bot/core/blob/develop/CHANGELOG.md#unreleased
[0.80.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0800---2022-11-09
[0.75.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0750---2021-12-29
[0.74.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0740---2021-06-26
[0.70.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0700---2020-12-21
[0.63.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0630---2020-06-17
[0.61.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0610---2019-10-31
[0.58.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0580---2019-06-26
[0.55.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0550---2018-12-20
[0.54.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0540---2018-07-21
[0.50.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0500---2017-10-17
[0.48.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0480---2017-08-26
[0.47.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0470---2017-08-06
[0.46.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0460---2017-07-15
[0.45.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0450---2017-06-25
[0.44.0]: https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0440---2017-04-25
[#580]: https://github.com/php-telegram-bot/core/pull/580

[PSR-3]: https://www.php-fig.org/psr/psr-3
[PSR-3 provider]: https://packagist.org/providers/psr/log-implementation
