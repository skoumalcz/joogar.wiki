This is brief introduction how to start using joogar as your ORM library. 

# Instalation
TODO gradle install

TODO ios install

# Create first model
With joogar you do not need to write any database creation script anymore. Just define your models and joogar will create database schema for you. For example:

#### Android
    public class Note extends JoogarRecord {
        private long id;
        private String text;
    }

#### iOS
    TODO

# Init joogar
We need to init joogar when your application starts. 

#### Android
Simply add in your Application onCreate method following lines:

    JoogarDatabaseBuilder builder = new JoogarDatabaseBuilder()
        .setVersion(1)
        .setDomainClasses(Note.class);

    Joogar.initForAndroid(this)
        .addDB(builder);

#### iOS
    TODO