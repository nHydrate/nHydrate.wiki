The nHydrate ORM is a modeler extension for Visual Studio. It allows for a modeling layer on top of Entity Framework Core. It  provides robust modeling capabilities while keeping your code model and database in sync. It provides database versioning. To start, open the Extension dialog from the Visual Studio 2017 Tools menu or the Extensions menu in Visual Studio 2019. In the left sidebar click the Online section and search for “nHydrate”. After selecting, press the download or install button.

After the extension is installed, you can start using it by adding a model. The easiest way to start is to create a blank solution and then in it create a .NET Core console application. The modeler must be in a project, so creating a console application provides a place to house the model file as well as build some tests later.

![](http://nhydrate.org/images/getting-started-1.png)

Right click the project and select Add New Item from the menu. The add item menu will appear. Select and nHydrate model file. A new model dialog prompt is shown asking for Company Name and Project Name. These will be used to create the data access and installer projects. The generated projects will be in the  [CompanyName].[ProjectName].[ProjectType] format. In this sample, I have used “Acme” and “TestProject” respectively. After setting values and pressing OK, a blank canvas will be visible.

The Visual Studio toolbox has an nHydrate section when a model is open. Drag two entities onto the canvas. I have named them “Customer” and “Order”. In the Customer entity, change the default primary key to “CustomerId” and then add two properties “FirstName” and “LastName”. There are numerous attributes that can be set on each entity property such as nullable, indexable, etc. On the second entity, name it “Order” and add two properties “CustomerId” and “Price”, both non-nullable.

![](http://nhydrate.org/images/getting-started-2.png)

Now a relationship can be drawn between them. In the toolbox, click the “Association” item and click the Customer entity (as the parent) and drag a line to the Order entity (with the foreign key). A dialog is displayed to confirm the association. Since the primary key of the first table matches a property in the target table, it defaults to this field to make the association. Press the OK button a new relationship is formed. This is a full model and can be generated. 

![](http://nhydrate.org/images/getting-started-3.png)

Right-click on a blank section of canvas and choose the Model|Generate menu. There are three generators out of the box. The first creates the actual data access layer (DAL) of C# objects. The other two are for database installers: one each for SQL Server and Postgres. Uncheck Postgres and just create the DAL and SQL installer.

![](http://nhydrate.org/images/getting-started-4.png)

After the two projects are created, the solution should now have three projects in it. It is not quite ready to run yet. Entity Framework can be used with multiple database providers so a specific one must be setup in order to make an actual database connection. When compiling the solution, there is one intentional error. Click on the error and notice that it is in the data context OnConfiguring method. This is where the actual data provider must be setup. There are instructions on how to do this. 

First add the proper provider to the project. In the “Step 1” instructions there are multiple providers that can be used. Copy “Microsoft.EntityFrameworkCore.SqlServer” and open the NuGet packages under the project dependencies. In NuGet search online for “Microsoft.EntityFrameworkCore.SqlServer”. Add the appropriate version.

Second delete the lines that cause an error. Since this solution will use a SQL Server database, follow the instructions for this provider. Delete the exception line and uncomment the line that starts with “optionsBuilder.UseSqlServer...”. This will enable SQL Server. That is all that needs to be done to create a data access layer for SQL Server.

To setup a new  database, run the installer on the command line with the proper parameters. It can be run directly from the VS environment by opening the Install project properties and navigating to the “Debug” tab. Enter the connection information similar to this to create a new SQL Server database with the proper schema.

```
/create /newdb:TestProject /master:"server=.;initial catalog=master;Integrated Security=SSPI;" /connectionstring:"server=.;initial catalog=TestProject;Integrated Security=SSPI;"
```

Now that the database is created and has the proper schema created, the DAL can access it. In the console project, add a reference to the Acme.TestProject.EFDAL project. The following code will create a new Customer entity and add it to the database.

```C#
var connectionString = "server=.;initial catalog=TestProject;Integrated Security=SSPI;";
using (var context = new TestProjectEntities(connectionString))
{
    var newCustomer = new Customer
    {
        FirstName = "John",
        LastName = "Doe"
    };
    context.AddItem(newCustomer);
    context.SaveChanges();
}
```

Now the generated code model is normal Entity Framework. The modeler manages the model and allows for teams to change any aspect of a model with tracking. The installer will track changes made in the model such as adding tables, renaming tables or columns, changing data types, adding static data, etc. Models with any level of complexity can be changed by multiple people while keeping track of changes and generating modification scripts as needed.
