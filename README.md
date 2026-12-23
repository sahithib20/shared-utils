
# shared-utils

Small Go helpers shared by Brightpath services.

## Packages

- `retry`: exponential backoff.
- `money`: rounding and formatting in cents.
- `hash`: password hashing.

## Usage

### Retry

The `retry` package runs a function multiple times with an exponentially increasing delay between attempts.

```go
package main

import (
	"fmt"
	"time"

	"github.com/brightpath-developer/shared-utils/retry"
)

func main() {
	err := retry.Do(3, time.Second, func() error {
		fmt.Println("Trying...")
		return nil
	})

	if err != nil {
		fmt.Println("Operation failed:", err)
	}
}
```

### Money

The `money` package converts dollar amounts to cents and formats cents as dollar values.

```go
package main

import (
	"fmt"

	"github.com/brightpath-developer/shared-utils/money"
)

func main() {
	cents := money.Round(12.345)
	fmt.Println(cents)              // 1235
	fmt.Println(money.Format(cents)) // $12.35
}
```

### Hash

The `hash` package provides functions to hash passwords and verify them.

```go
package main

import (
	"fmt"

	"github.com/brightpath-developer/shared-utils/hash"
)

func main() {
	password := "my-secret-password"

	hashedPassword, err := hash.Password(password)
	if err != nil {
		fmt.Println("Error hashing password:", err)
		return
	}

	fmt.Println(hash.Check(hashedPassword, password)) // true
}
```
