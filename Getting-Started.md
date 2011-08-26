The project draws inspiration from GORM for grails or Active Record for Rails. These patterns have been hugely successful in the web world, and have set a benchmark for libraries for database access.

The basic objectives of the library  are:

1. Creation and management of database and connection.

2. Simple and Intuitive API for database querying.

3. Simple CRUD operations.


An example project using the library is present at https://github.com/satyan/SugarExample

_Usage_

**Android Manifest file:**

Include the `android:name` attribute in the `application` tag. SugarApp extends android’s Application and initiates the database creation for the project. By including the attribute, you’re basically starting with SugarApp instead of android’s Application class. If you intend to write your own Application class, you can extend SugarApp.


`<?xml version="1.0" encoding="utf-8"?>`

`<manifest..>`

`<application.. android:name="com.orm.SugarApp">`

`.....`

`</application>`

`</manifest>`

**Entities**

The entities need to inherit from `SugarRecord` including a typed parameter. SugarRecord provides for all the CRUD methods that will be available to the entity classes.

`public class Note extends SugarRecord<Note>{`

`     private String title;`

`     private String description;`

`     public Note(Context context){`

`       super(context);`

`     }`

`     ...`

`}`

Thats about it. Configuration is done. You’re ready to dive into the sweetness of Sugar. (OK.. I couldn’t stop myself from saying this.)

_# inserting values_

`Note note = new Note(context, "Note 1");`

`note.save();`
 
_# query_

`Note.findById(context, Note.class, 1);`

`Note.find(context, Note.class, "title=?", new String[]{"Note 1"});`
 
_# delete_

`Note note = Note.findById(context, Note.class, 1);`

`note.delete();`
 
_# few more.._
`Note.listAll(context, Note.class);`

`Note.deleteAll(context, Note.class);`

Nice.. All done. Happy Android hacking.
