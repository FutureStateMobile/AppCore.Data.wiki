Running your migrations are quite easy.

First, just create an instance of the `MigrationRunner` using whichever DbProvider you choose (Sqlite or SqlServer at this time). Then call the RunAll method on that instance, passing the SystemRole ( Server or Client), and a list of Migrations.

        public static void RunMigrations ( IDbProvider dbProvider )
        {
            var migrationRunner = new MigrationRunner( dbProvider );
            migrationRunner.RunAll( SystemRole.Server, new List<IMigration>{ new Migration001() } );
        }

In the above example, we're injecting the DbProvider. That's because when it's run on the client, you'll probably want to use an IoC container to resolve the appropriate one. For example, we use [MvvmCross](https://github.com/MvvmCross/MvvmCross/) in our mobile apps, so in each specific app we register the DbProvider in the Mvx IoC Container.


**Example for MvvmCross**

    // in the android / ios specific app
    public class Setup : MvxAndroidSetup
    {
        public Setup(Context applicationContext) : base(applicationContext)
        {
        }

        protected override IMvxApplication CreateApp()
        {
             Mvx.RegisterSingleton(() => new DbProvider("my-database-name") as IDbProvider);
         }
    }

<!-- -->

    // In the PCL of your app
    public class App : MvxApplication
    {
        public override void Initialize()
        {
            var migrationRunner = new MigrationRunner(Mvx.Resolve<IDbProvider>());
            migrationRunner.RunAll( SystemRole.Client, new List<IMigration>{ new Migration001() } );
        }
    }
