Database without indexes is only heap of data and database engine have to go through all data in the table to find what you are asking for. Properly defined indexes drastically improve reading performance. 

Because there is SQLite database under the hood please refer to [article about indexes (for beginners)](https://www.sqlite.org/queryplanner.html) or [article about SQLite optimizer (advanced)](https://www.sqlite.org/optoverview.html) for more information how indexes works in SQLite. 

Rest of the article describes how to define indexes in joogar. 

## Field level indexes

You could define indexes for particular fields. This is useful for simple queries with only one condition or ordering by one column. Add index on field is as simple as adding @Index annotation to the field. 

#### Android

```java
public class Note extends JoogarRecord {
    private long timestamp;

    @Index
    private String text;
}
```

#### iOS
    TODO

## Class level indexes

Indexes on class level are useful in this cases:

* You want to define compound index.