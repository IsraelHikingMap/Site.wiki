From time to time you'll need to update the database. In order to do so follow these steps:
1. Add a class/several classes to `IsraelHiking.Common` - These should be POCOs with data annotations such as `Key`, `ForeignKey`, etc...
2. Add a `DbSet` to `IsraelHikingDbContext`.
3. From Package manager run the following command:
 3.1 Change the Default Project to `IsraelHiking.DataAccess`
 3.2. `Add-Migration your-migration-name`
 3.3. This should add some files to `Migration` folder inside `IsraelHiking.DataAccess`.
 3.4. `Update-Database` - this should update the database for your local server
 3.5. `Script-Migration -From previous -To your-migration-name` - this should generate an SQL script that can be ran on the server to update the database.