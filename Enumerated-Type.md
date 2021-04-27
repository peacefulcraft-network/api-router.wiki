The Enumerated type class is probably the second most powerful part of this framework. Our implementation is [here](https://github.com/peacefulcraft-network/api-router/blob/main/src/enum/Enum.php). It is a fairly light-weight implementation. PHP's `ReflectionClass` is used, but there is some caching to save some calls to `getConstants()`.

To create your own types, simply extend the Enum class.
```php
use net\peacefulcraft\apirouter\enum\Enum;

class AccountType extends Enum {
  /*
    The internal enum values can be anything that implements the Stringable interface, or can be cast/coerced into a string.
  */
  const USER = "user";
  const MODERATOR = "moderator";
  const ADMIN = "admin";
}
```

### Instantiating
```php
$account_type = new AccountType("user");
$account_type = new AccountType(AccountType::USER);
$account_type = new AccountType("administrator"); // will throw a RuntimeException because there is no const with value "administrator"
```

### Comparison
These custom types can be used mostly intuitively. There are a few gotchas. They're not special cases, but you have to understand how PHP type coercion works when using loose v.s. strict comparisons. All the behavior is vanilla PHP. Enum comparison relies on the underlying type being `Stringable` so when doing comparisons, the Enum wrapper object can be cast to a string, but that doesn't always happen automatically depending on your comparison operator.
```php
$account_type = new AccountType("user");
$account_type2 = new AccountType("user");
if ($account_type == "user") // true, coerced into string
if ($account_type == "USer") // true, coerced into string and we are doing a case-insensitive comparison
if ($account_type == $account_type2) // true, coerced into string

if ($account_type === "user") // false because $account_type is not coerced in a string
if ($account_type === $account_type2) // false because $account_type[2] is not coerced in a string
if ((string) $account_type === "user") // true because we tell PHP explicitly to cast $account_type into a string
if ((string) $account_type === "User") // false because the Account::USER type is defined as 'user' lowercase and this is a case-sensitive compare
```

### Reading and Updating values
```php
////////////////
$account_type = new AccountType("user");
echo $account_type; // user
json_encode($account_type); // "user" (note the quotes)
echo $account_type->_value; // user

$account_type->_value = "moderator"; // no return, updates Enum value
$account_type->_value = "guest"; // throws RuntimeException because there is no const with value "guest" on this enum
```

### Other useful Enum methods
```php
AccountType::keyOf("moderator"); // returns 'MODERATOR'. Find the cost with the string value 'moderator'. This is case sensitive.
AccountType::valueOf("MODERATOR"); // returns 'moderator' because that is the value of const MODERATOR. This is case sensitive.
```