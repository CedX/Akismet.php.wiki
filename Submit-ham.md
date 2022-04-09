This call is intended for the submission of false positives - items that were incorrectly classified as spam by Akismet.
It takes identical arguments as [comment check](Comment-check) and [submit spam](Submit-spam).

```php
Client->submitHam(Comment $comment): void
```

Remember that, as explained in the [submit spam](Submit-spam) documentation, you should ensure
that any values you're passing here match up with the original and corresponding [comment check](Comment-check) call.

See the [Akismet API documentation](https://akismet.com/development/api/#submit-ham) for more information.

## Parameters

### Comment **$comment**
The user's `Comment` to be submitted, incorrectly classified as spam.

> Ideally, it should be the same object as the one passed to the original [comment check](Comment-check) API call.

## Return value
None.

The method throws a `ClientException` when an error occurs.
The exception `getMessage()` usually includes some debug information, provided by the `X-akismet-debug-help` HTTP header, about what exactly was invalid about the call.

## Example

```php
use Akismet\{Author, Blog, Client, ClientException, Comment};
use Nyholm\Psr7\Uri;

function main(): void {
  try {
    $blog = new Blog(new Uri("https://www.yourblog.com"));
    $client = new Client("123YourAPIKey", $blog);

    $comment = (new Comment(new Author))->setContent("A valid user comment (ham)");
    $result = $client->checkComment($comment);
    // Got `CheckResult::isSpam`, but `CheckResult::isHam` expected.

    print "The comment was incorrectly classified as spam.";
    $client->submitHam($comment);
  }

  catch (ClientException $e) {
    print "An error occurred: {$e->getMessage()}";
  }
}
```