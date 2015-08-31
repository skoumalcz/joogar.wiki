# The basics
To work with joogar you have to initialize it. 

#### Android
If joogar is widely used in your app, it is recomended to be initialized in your `Application` `onCreate` method:

    JoogarDatabaseBuilder builder = new JoogarDatabaseBuilder()
        .setVersion(1)
        .setDomainClasses(Note.class);

    Joogar.initForAndroid(this)
        .addDB(builder);

The alternative is to place code above in `Activity`, `Service`, etc. and call `Joogar.getInstance().close()` when it is no longer needed. 

#### iOS

TODO

# Database builder
To connect to particular database file (or create new one) database builder is required. Step one is to say where is (will be) your database file placed. The default behavior is to look for database file "joogar" in application directory and open it or create new one. This could be little bit adjusted by setting database name, which is necessary if you want to connect to more database files:

#### Android

    JoogarDatabaseBuilder officeBuilder = new JoogarDatabaseBuilder()
        .setName("office")
        .setDomainClasses(Note.class, CalendarEvent.class);

    JoogarDatabaseBuilder settingsBuilder = new JoogarDatabaseBuilder()
        .setName("settings")
        .setDomainClasses(Setting.class);

    Joogar.initForAndroid(this)
        .addDB(officeBuilder)
        .addDB(settingsBuilder);

#### iOS

TODO

With code above you connected two SQLite database files, both in default location. One for office agendas and another for handling application settings. 

You may need to be more concrete and define exact path to your database file:

    JoogarDatabaseBuilder builder = new JoogarDatabaseBuilder()
        .setFile(new File("/sdcard/mycoolapp/somedir/data.db")
        .setDomainClasses(Note.class);

    Joogar.initForAndroid(this)
        .addDB(builder);

Now you are connected to your desired database file.

# Domain classes
This is the way to define what data are in which database and to allow joogar [[create or upgrade database schema|Creating-schema-&-migration]].