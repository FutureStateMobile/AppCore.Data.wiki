Migrations are a key point of your application. With that in mind we've created a way to run a migration cross platform.

Here's an example of how to create

  - Users table
  - Roles table
  - Join table

<!-- language: lang-csharp -->

        public MyMigrationConstructor(IDbProvider dbProvider)
        {
            DbProvider = dbProvider;
        }

        public void Migrate()
        {
            var migration = new DbMigration(DbProvider.Dialect);
            var database = new Database(DbProvider.DatabaseName, DbProvider.Dialect);

            var usersTable = database.AddTable("Users");
            usersTable.AddColumn("Id", typeof(Guid)).PrimaryKey().NotNullable();
            usersTable.AddColumn("FirstName", typeof(string), 100);
            usersTable.AddColumn("LastName", typeof(string), 100);
            usersTable.AddColumn("Email", typeof(string), 100).NotNullable().Unique();
            usersTable.AddColumn("PasswordHash", typeof(string), 4000).Nullable();
            usersTable.AddColumn("IsSystem", typeof(bool)).NotNullable(false);

            var rolesTable = database.AddTable("Roles");
            rolesTable.AddColumn("Id", typeof(Guid)).PrimaryKey().NotNullable();
            rolesTable.AddColumn("Name", typeof(string), 100).NotNullable();
            rolesTable.AddColumn("Description", typeof(string), 100).NotNullable();
            rolesTable.AddColumn("IsSystem", typeof(bool)).NotNullable(false);

            // ManyToMany Join Tables are currently handled under the covers (without an associated model)
            // NOTE TABLE NAME - THIS IS OPINIONATED, AND CURRENTLY CANNOT BE DEVIATED FROM.
            //         - it's alphabetic (roles < users)
            //         - it's joined with an underscore ( _ ) 
            //         - it uses the plural name (user[s] and role[s])
            var usersRolesTable = database.AddTable("Roles_Users").CompositeKey("UserId", "RoleId");
            usersRolesTable.AddColumn("RoleId", typeof(Guid)).ForeignKey("Roles", "Id");
            usersRolesTable.AddColumn("UserId", typeof(Guid)).ForeignKey("Users", "Id");

            // generate the ddl and execute
            DbProvider.ExecuteNonQuery(migration.GenerateDDL(database));
        }
