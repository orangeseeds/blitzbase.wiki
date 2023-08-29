##### Base Model
creates a base model and columns like
- id
- created_at
- updated_at
- is_new => to either create a create migration or an update migration

---
##### Collections
creates \_collections table in the DB with columns
- Base Model => for the above listed fields
- Name
- Type => base | auth | view
- Schema => contains the JSON containing schema of a collection
- Indexes
- List Rules
- View Rules
- Create Rules
- Update Rules
- Delete Rules
- [[Integrate Models with dbx Tables#**Options**|Options]] => (view | base | auth) Options

To check out how to load data into collection from request check out [[Integrate Models with dbx Tables#Loading Into Collection From Request|Loading Into Collection From Request]].


##### Options
_view options_ basically act like views in databases, they might contain queries to fetch certain data.
```JSON
{
	"query" : "select username, email from users;"
}
```

_auth options_ act like validators for fields in the "auth" type collection.
- Allow Login Using Username
- Allow Login Using Email
- Min Password Length
- Only Emails of certain domain

_base options_ are basically just a placeholder.

---
##### Schema 
To convert any value type to basic datatype to fit inside the DB column you can use __sql.Valuer__.
```go
type YesNoEnum bool

// Value - Implementation of valuer for database/sql
func (yne YesNoEnum) Value() (driver.Value, error) {
    // value needs to be a base driver.Value type
    // such as bool.
	return bool(yne), nil
}

const (
	Yes YesNoEnum = true
	No            = false
)
```

And just to the thing the way around we can use the __sql.Scanner__, to fit data from the column to our datatypes.
```go
// Scan - Implement the database/sql scanner interface
func (yne *YesNoEnum) Scan(value interface{}) error {
	// if value is nil, false
	if value == nil {
		// set the value of the pointer yne to YesNoEnum(false)
		*yne = YesNoEnum(false)
		return nil
	}
	if bv, err := driver.Bool.ConvertValue(value); err == nil {
		// if this is a bool type
		if v, ok := bv.(bool); ok {
			// set the value of the pointer yne to YesNoEnum(v)
			*yne = YesNoEnum(v)
			return nil
		}
	}
	// otherwise, return an error
	return errors.New("failed to scan YesNoEnum")
}
```
---

##### Loading Into Collection From Request

- create a function to get all collection names.
- create a middleware to check if the collection is present.

![image](https://github.com/orangeseeds/Blitzbase/assets/58601720/374af4b6-6300-4975-a550-8c1613511b27)