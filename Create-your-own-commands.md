***
You have to install or update composer, set your webhook and check if preset commands work correctly before trying to create custom commands.
***

* Just copy [`examples/hook.php`](https://github.com/akalongman/php-telegram-bot/blob/master/examples/hook.php) and paste it to your hook address.

### Step One

Create a folder where your custom commands will be living (e.g. `Commands` in the current directory).
Then add your custom commands path to the list of command locations in your [`hook.php`](https://github.com/akalongman/php-telegram-bot/blob/master/examples/hook.php):
```php
$commands_path = __DIR__ . '/Commands/';
...
$telegram->addCommandsPath($commands_path);
```

### Step Two

Assume that we want to create a test command with usage `/test`.

Create a new `.php` file named `TestCommand.php` in your custom commands folder (that we added in Step One)

**NOTE:** The first letter of the filename and the word "Command" must be in uppercase. All other letters are lower case (e.g. `TestCommand.php`, `TestwithmultiplewordsCommand.php`)

### Step Three

Decide if the command you want to create is for all users or only admins.

- User command: Command needs to belong to the `UserCommands` namespace and extend the `UserCommand` class.
- Admin command: Command needs to belong to the `AdminCommands` namespace and extend the `AdminCommand` class.

First of all define `namespace` and `use` dependencies for the new command class in `TestCommand.php` file (our TestCommand should be available to all users, so it will belong to the `UserCommands` namespace):
```php
namespace Longman\TelegramBot\Commands\UserCommands;

use Longman\TelegramBot\Commands\UserCommand;
use Longman\TelegramBot\Request;
```

### Step Four

Now create a class named `TestCommand` (identical to your filename) that extends the `UserCommand` class:
```php
class TestCommand extends UserCommand
{
```

### Step Five

Define properties:
```php
    protected $name = 'test';                      // Your command's name
    protected $description = 'A command for test'; // Your command description
    protected $usage = '/test';                    // Usage of your command
    protected $version = '1.0.0';                  // Version of your command
```

### Step Six

Every command must have a method called `execute`, which gets executed when your command is called. You can create your own methods inside your new command class, but you have to call them from within `execute`.

`execute` method:
```php
    public function execute()
    {
        $message = $this->getMessage();           // Get Message object

        $chat_id = $message->getChat()->getId();  // Get the current Chat ID

        $data = [];                               // Set up the new message data
        $data['chat_id'] = $chat_id;              // Set Chat ID to send the message to
        $data['text'] = 'This is just a Test...'; // Set message to send

        return Request::sendMessage($data);       // Send message!
    }
}
```

Now system will automatically find your new command and when a user types `/test`, the bot will answer with `This is just a Test...`.

### Conclusion

So as you can see, creating a custom command is very easy. For more complex commands, be sure to check out the [`examples/Commands`](https://github.com/akalongman/php-telegram-bot/tree/master/examples/Commands) folder.

Here is the full `TestCommand.php` for reference:
```php
<?php

namespace Longman\TelegramBot\Commands\UserCommands;

use Longman\TelegramBot\Commands\UserCommand;
use Longman\TelegramBot\Request;

class TestCommand extends UserCommand
{
    protected $name = 'test';                      // Your command's name
    protected $description = 'A command for test'; // Your command description
    protected $usage = '/test';                    // Usage of your command
    protected $version = '1.0.0';                  // Version of your command

    public function execute()
    {
        $message = $this->getMessage();           // Get Message object

        $chat_id = $message->getChat()->getId();  // Get the current Chat ID

        $data = [];                               // Set up the new message data
        $data['chat_id'] = $chat_id;              // Set Chat ID to send the message to
        $data['text'] = 'This is just a Test...'; // Set message to send

        return Request::sendMessage($data);       // Send message!
    }
}
```
