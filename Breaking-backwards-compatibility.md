This library is still under heavy development, so some changes will break backwards compatibility (BC).
We try to keep breaking changes to a minimum, but also try to create the best solution for any given situation.

Here is a list of BC breaking changes in each version.

## [0.44.0](https://github.com/php-telegram-bot/core/blob/master/CHANGELOG.md#0440---2017-04-25)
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