This is brief introduction how to start using joogar as your ORM library. 

## Instalation

#### Android
Download the latest JAR:

[ ![Download](https://api.bintray.com/packages/skoumal/maven/joogar/images/download.svg) ](https://bintray.com/skoumal/maven/joogar/_latestVersion)

or via Gradle:

```groovy
compile 'net.skoumal.joogar:joogar:0.1.5'
```

#### iOS
TODO ios install

## Create first model
With joogar you do not need to write any database creation script anymore. Just define your models and joogar will create database schema for you. For example:

#### Android

```java
public class Note extends JoogarRecord {
    private long timestamp;
    private String text;
}
```

#### iOS
    TODO

Please notice that record id is already defined in JoogarRecord. 

## Init joogar
We need to init joogar when your application starts. 

#### Android
Simply add in your Application onCreate method following lines:

```java
JoogarDatabaseBuilder builder = new JoogarDatabaseBuilder()
    .setVersion(1)
    .setDomainClasses(Note.class);

Joogar.initForAndroid(this)
    .addDB(builder);
```

#### iOS
    TODO

## Use joogar
Your database schema as well as joogar it self is ready to use! Following examples shows how to add new note and eventually find it. 

#### Android
Save:

```java
Note note = new Note();
note.text = "Joogar is best ORM!";
long noteId = note.save();
```

Find:

```java
Note note = JoogarRecord.findById(Note.class, noteId);
```

#### iOS
    TODO

## Debug logs

To show more verbose logging call:

    Joogar.setDebug(true);