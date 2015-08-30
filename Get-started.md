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