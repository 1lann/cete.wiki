Filtering operates on `Range`s. It scans the range and skips any documents that the provided filter function returns false for. [GoDoc](https://godoc.org/github.com/1lann/cete#Range.Filter)

Here's a simple example of filtering:

```go
package main

import (
	"github.com/1lann/cete"
	"fmt"
)

type Person struct {
	Name string
	Age int
}

func main() {
	db, _ := cete.Open("./cete_data")

	defer db.Close()

	db.NewTable("people")
	db.Table("people").Set("ash", Person{
		Name: "Ash Ketchum",
		Age: 10,
	})
	db.Table("people").Set("brock", Person{
		Name: "Brock",
		Age: 15,
	})

	// Find who is older than 13
	r := db.Table("people").All().Filter(func(doc cete.Document) bool {
		return doc.QueryInt("Age") > 13
	})

	var person Person
	r.Next(&person)
	fmt.Printf("%+v\n", person) // Should print Brock's information
}
```

A more advanced example with logic could be the following
```go
r := db.Table("people").All().Filter(func(doc cete.Document) bool {
	return doc.QueryInt("Age") > 13
})
``