## Requirements
Before installing **Akismet for PHP**, you need to make sure you have [PHP](https://www.php.net)
and [Composer](https://getcomposer.org), the PHP package manager, up and running.

You can verify if you're already good to go with the following commands:

```shell
php --version
# PHP 8.1.7 (cli) (built: Jun  7 2022 21:45:03) (NTS Visual C++ 2019 x64)

composer --version
# Composer version 2.3.7 2022-06-06 16:43:28
```

## Installing with Composer package manager

### 1. Install it
From a command prompt, run:

```shell
composer require cedx/akismet
```

### 2. Import it
Now in your [PHP](https://www.php.net) code, you can use:

```php
use Akismet\{
  Author,
  Blog,
  CheckResult,
  Client,
  Comment
};
```