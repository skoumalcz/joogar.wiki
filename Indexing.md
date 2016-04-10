Database without indexes is only heap of data and database engine have to go through all data in the table to find what you are asking for. Properly defined indexes drastically improve reading performance. 

Because there is SQLite database under the hood please refer to [article about indexes (for beginners)](https://www.sqlite.org/queryplanner.html) or [article about SQLite optimizer (advanced)](https://www.sqlite.org/optoverview.html) for more information how indexes work in SQLite. 

Rest of the article describes how to define indexes in joogar. 

## Field level indexes

You could define indexes for particular fields. This is useful for simple queries with only one condition or ordering by one column. Defining index on field is as simple as adding `@Index` annotation to the field. 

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

## Class-level indexes

Indexes on class-level are useful if you want to define:

* multi-column index (not possible with field indexes)
* multiple indexes

You could combine field-level index with class-level indexes. Please notice that columns are stated as class-field names, not real column names. Order of columns in multi-column index [is important](https://www.sqlite.org/queryplanner.html). 

#### Android

```java
@TableIndex(columns = {"text", "creationDate"})
public class Note extends JoogarRecord {
    private long creationDate;

    @Index
    private String text;
}
```

#### iOS
    TODO

You can also define multiple `@TableIndex` annotations for one class.

#### Android

```java
@TableIndexes (indexes = {
    @TableIndex (columns = {"creationDate", "text"}),
    @TableIndex (columns = {"text"})
})
public class Note extends JoogarRecord {
    private long creationDate;
    private String text;
}
```

#### iOS
    TODO
