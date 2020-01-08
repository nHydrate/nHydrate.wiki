Table auditing is one of the easiest and at the same time most useful features of the framework. This is a very nice feature for governmental compliance, financial-systems logging, or just tracking how your data changes. The concept is quite simple. When table auditing is turned on, all changes to any row in that table is logged in a shadow table. The shadow table is a schema copy of the real table with some additional fields for tracking. Each time a CRUD operation is performed, the action is also logged via database triggers to the shadow table. This system is completely autonomous and there is nothing more that you need to do from a programmatic standpoint. Simply set the AllowAuditTracking field of an entity to true and the table will be tracked.

Now that is simple on the surface but there is a layer of complexity going on in the background of course. The installer handles all of these steps. Enabling table audits automatically creates scripts for the triggers and shadow table creation or updating. Each shadow table is named "__AUDIT__[TableName]". So looking at your database it is easy to determine which ones are the audit tables. Keep in mind that you should not manually change these tables as they are maintained by the framework.

Where this functionality really shines is the querying mechanism. You do not need to query these tables directly. A separate audit context is created that allows LINQ queries to be written directly against the shadow tables.

```C#
var customerId = 0;
using (var context = new MyEntities())
{
    //Get the first customer in the list
    var customer = context.Customer.FirstOrDefault();
    customerId = customer.CustomerId
}

//Use the Audit context to query audit records
using (var context = new MyAuditEntities())
{
    //Get all audit records for this customer
    //Take 100 records from yesterday
    var startDate = DateTime.Now.Date.AddDays(-1);
    var endDate = startDate.AddDays(1);
    var auditRecords = context.CustomerAudit
      .Where(x => x.CustomerId == customerId && startDate <= x.AuditDate && x.AuditDate < endDate)
      .Take(100)
      .OrderBy(x => x.AuditDate)
      .ToList();

    //Loop and show all audit records in output window
    foreach (var audit in auditRecords)
    {
        System.Diagnostics.Debug.WriteLine(
		audit.AuditDate.ToShortDateString() + " ," +
		audit.AuditType.ToString() + ", " +
		audit.Code);
    }
}
```

Each audit record has the date it was created and the type of operation the record represents: add, edit, or delete. You can order the returned record list using standard LINQ in any way you wish. These records provide all the changes that have occurred on a specific entity across time. You can reconstruct the change line from this record history. However there is no need to do this manually.
Each strongly-typed Audit class has a static method on it named "Compare", which returns a set of differences. You can enumerate though the collection to get an original value and a new value for each field that has changed. Only changed fields are in the difference list.

```C#
//Assume there are 2 update records
var ca2 = auditRecords.First();
var ca1 = auditRecords.Last();
			
//Compare the orig and the newer one
var result = CustomerAudit.CompareAudits(ca1, ca2);
			
//Loop though results and show field differences
foreach (ICustomerAuditResultFieldCompare item in result.Differences)
{
	var display1 = ((item.Value1 == null) ? "(NULL)" : item.Value1.ToString());
	var display2 = ((item.Value2 == null) ? "(NULL)" : item.Value2.ToString());
	System.Diagnostics.Debug.WriteLine(
		"Field: " + item.Field.ToString() + " " +
		"Orig Value: " + display1 + " " +
		"New Value: " + display2 + " "
		);
}
```