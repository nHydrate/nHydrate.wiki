Standard Entity Framework requires that an intermediate entity be created and maintained in order to support this type of relation. This is of course required in a relational database, but there is no reason to require it in a code model. The relation type is [explained here](https://www.learnentityframeworkcore.com/configuration/many-to-many-relationship-configuration). The example has a Book and Category entity type and each can be related to have any number of the other. This is a many-to-many. However EF requires a BookEntity object in the middle. The nHydrate templates will create these entities but with extension methods that allow you to associate a Book with a Category and vice versa.

Normally you would have to create code like this.

```C#
// Standard Entity Framework
var newBook = new Book();
var newCategory = new Category();
var newBookCategory = new BookCategory {
    Book = newBook,
    Category = newCategory
};
```
However now you can create these objects and simply associate them directly with each other. There is no need to ever deal with the intermediate table directly.

```C#
// nHydrate generated Entity Framework
var newBook = new Book();
var newCategory = new Category();
newBook.AssociateCategory(newCategory);
```

To access either side of the relationship, simply select the primary entity and loop through its associated entities.

```C#
var book = context.Book.FirstOrDefault();
foreach (var item in book.AssociatedCategoryList)
{
    Console.WriteLine(item.Name);
}
```