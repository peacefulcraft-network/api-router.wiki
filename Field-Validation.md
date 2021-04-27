Again, the included tools do not suffice for validating and sanitizing data before interacting directly with a database, shell, or filesystem. They are meant to be paired with your own validation logic and, or validation/sanitization methods from another source.

All validation methods are available in the [`net\peacefulcraft\apirouter\util\Validator` class](https://github.com/peacefulcraft-network/api-router/blob/main/src/util/Validator.php) as static methods. For example usage, see our [test suite](https://github.com/peacefulcraft-network/api-router/blob/main/test/tests/units/util/validator/ValidatorTest.php). The methods are fairly self explanatory.

```php
use net\peacefulcraft\apirouter\util\Validator
if (Validator::valueMeaningfullyExists($Router->getURIParameters()['email'])) {
  // Email is at least a non-null, non-zero length string or array
} else {
  // Email was probably undefined, null, or a zero-length countable
}
```