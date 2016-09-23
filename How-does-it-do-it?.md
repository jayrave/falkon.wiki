##Dependency
The following is true for an Android gradle project. For more configurations, check out the [advanced](https://github.com/jayrave/falkon/wiki/Advanced:-pick-&-choose-the-modules) section
```kotlin
// This is usually in the top-level build.gradle file
allprojects {
    repositories {
        jcenter() // Since all Falkon artifacts live in Bintray's jCenter
    }
}

// Include this in the module you wish to use Falkon in
dependencies {
    compile "com.jayrave.falkon:falkon-android:$falkonVersion"
}
```

##Simple tutorial
Let's look at the model that we will be saving to / retrieving from the database

```kotlin
// There is no need for the model to be a data class or to just contain read-only fields!
// These are just good recommendations (immutability for the win) 
data class User(
        val id: UUID,
        val name: String,
        val age: Int?,
        val address: String?,
        val lastSeenAt: Date
)
```

###TableConfiguration
Every table needs a configuration. This carries information like
- The database engine this table will talk with
- Converters to convert between Kotlin & SQL types

####Engine
There is a default implementation => `DefaultEngine`. This guy needs a core to talk with the actual database. To talk with Android's SQLite use `AndroidSqliteEngineCore`

```kotlin
val engine = DefaultEngine(AndroidSqliteEngineCore(new YourSqliteOpenHelper()))
```

There is a default implementation of `TableConfiguration` => `TableConfigurationImpl`. To build it, in addition to an engine, some more stuff are required.

```kotlin
val tableConfiguration = TableConfigurationImpl(
        engine = engine, // The engine we just built
        typeTranslator = AndroidSqliteTypeTranslator(), // How Kotlin types are stored in this particular db
        nameFormatter = CamelCaseToSnakeCaseFormatter() // How to derive table column name from object field name
)

// Converters must be registered to inform how to handle data conversion between
// Kotlin & database types. Converters are provided for all default types - Byte,
// Boolean, Char, Short, Int, Float, Long, Double & even for Enum types. 
tableConfiguration.registerDefaultConverters()

// You can register your custom converters too
// tableConfiguration.registerForNullableType()
```

###Table
Tables inform Falkon about how a model maps to a table. `BaseEnhancedTable` provides
a lot of defaults & is a good class to extend for you table mappings

```kotlin
class UsersTable(configuration: TableConfiguration, sqlBuilders: SqlBuilders) :
        BaseEnhancedTable<User, UUID, UsersDao>(
                "users", configuration, sqlBuilders.createTableSqlBuilder) {

    val id = col(name = "id", User::id)
    val name = col(User::name, maxSize = 255) // If a name isn't given, it will be derived from the field name
    val age = col(User::age, isNonNull = false) // isNonNull adds NOT NULL to the column definition
    val address = col(User::address, isUnique = true) // isNonNull adds UNIQUE to the column definition
    val lastSeenAt = col(User::lastSeenAt, converter = dateConverter) // Custom converters can be specified

    override val idColumn: EnhancedColumn<User, UUID> get() = id // This points to the primary key
    override val dao: UsersDao = UsersDao(this, sqlBuilders) // DAO associated with this table
    override fun create(value: Value<User>): User {
        return User(value of id, value of name, value of age, value of address, value of lastSeenAt)
    }
}
```

###DAO
All the builders (for insert, update, delete & query) in the following section are context aware (suggests appropriate methods at appropriate time when used as a fluent-interface) & are type-safe

####Insert
```kotlin
// Models can be directly inserted
usersTable.dao.insert(createRandomUser())
usersTable.dao.insert(listOf(createRandomUser(), createRandomUser(), createRandomUser()))

// An InsertBuilder is provided for greater flexibility
usersTable.dao.insertBuilder()
    .set(usersTable.id, UUID.randomUUID())
    .set(usersTable.age, 42)
    .insert()
```

####Update
```kotlin
// Models can be directly updated
usersTable.dao.update(editedUser)
usersTable.dao.update(listOf(editedUser1, editedUser2))

// An UpdateBuilder is provided for greater flexibility
usersTable.dao.updateBuilder()
        .set(usersTable.lastSeenAt, Date())
        .where()
        .eq(usersTable.id, newUsers.first().id)
        .update()
```

####Delete
```kotlin
// Models can be directly deleted
usersTable.dao.delete(user)
usersTable.dao.delete(listOf(user1, user2))

// Models can be deleted by IDs too
usersTable.dao.deleteById(user.id)
usersTable.dao.deleteById(listOf(user1.id, user2.id))

// A DeleteBuilder is provided for greater flexibility
usersTable.dao.deleteBuilder()
        .where()
        .eq(usersTable.id, newUsers.first().id)
        .delete()
```

####Query
```kotlin
// There are several convenience methods
usersTable.dao.findById(user.id)
usersTable.dao.findAll()

// A QueryBuilder is provided for greater flexibility
usersTable.dao.queryBuilder()
        .where()
        .gt(usersTable.lastSeenAt, thresholdDate)
        .compile()
        .extractAllModelsAndClose(usersTable) { it.qualifiedName }
```

##Going deeper
There are a lot more features to discover
- Logger (to log all SQL, along with the arguments)
- DbEventListener (get notified on insert, update & delete events)
- Transactions (nested transactions are supported too)
- Compiled statements (for performance & re-use)
- Type-safe JOIN capable query builder
- etc.

To learn more check out
- [Sample project](https://github.com/jayrave/falkon/tree/master/sample-android)
- Unit tests
- Dive into source code (it is open-source :))