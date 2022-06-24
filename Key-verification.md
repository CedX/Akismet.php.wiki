Key verification authenticates your API key before calling the [comment check](Comment-check),
[submit spam](Submit-spam) or [submit ham](Submit-ham) methods.

```php
Client->verifyKey(): bool
```

This is the first call that you should make to Akismet and is especially useful
if you will have multiple users with their own Akismet subscriptions using your application.

See the [Akismet API documentation](https://akismet.com/development/api/#verify-key) for more information.

## Parameters
None.

## Return value
A `bool` value indicating whether the client's API key is valid.

The method throws a `Psr\Http\Client\ClientExceptionInterface` when an error occurs.
The exception `getMessage()` usually includes some debug information, provided by the `X-akismet-debug-help` HTTP header, about what exactly was invalid about the call.

## Example
```php
use Akismet\{Blog, Client};
use Psr\Http\Client\ClientExceptionInterface;

try {
  $blog = new Blog("https://www.yourblog.com");
  $client = new Client("123YourAPIKey", $blog);

  $isValid = $client->verifyKey();
  print $isValid ? "The API key is valid." : "The API key is invalid.";
}

catch (ClientExceptionInterface $e) {
  print "An error occurred: {$e->getMessage()}";
}
```

See the [API reference](https://cedx.github.io/akismet.php) for detailed information
about the `Client` and `Blog` classes, and their properties and methods.