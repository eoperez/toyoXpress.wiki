# User Stories
> 1. As an owner I should be able to configure my store branding, add new users, associate roles and review all available reports.

> 2. As store manager I should be able to manage my inventory, apply prices based, generate barcode labels, and locate any item in the store using a shelf label.

> 3. As store employee I should be able to find an item to an order and complete a sell operation.

# High level requirements
1. System must authenticate users and authorized based on: A) owner B) store manager C) store employee. Users could have more than one role.
2. System should have a settings page to configure as minimum: languages and store branding.
3. Store manager must be able to add "categories" to classify inventory items. Categories must have a name and visible id.
4. Store manager must be able to manage inventory items. Items must have:
> * Number (Unique/indexed)
> * Name (text)
> * Description (long text)
> * Category (from categories)
> * Cost (currency)
> * Price table: A) Discount % (number), B) Suggested price (currency) C) Margin (number) 
5. Store manager should be able to import items using a tab delimited flat file like: 

   `NUMBER   NAME   DESC   CAT   COST`

6. Store manager should be able list all items and search by number, name or category.
7. Store manager should be able to generate barcode label for selected item.


# Use Cases

## Owner
* 0.1 Add User
* 0.2 Apply permissions 
* 0.3 Edit System Settings

## Store manager
Working with Items categories:
* 1.1 View all items categories
* 1.2 Add a category
* 1.3 Edit a category
* 1.4 Delete one or more categories
* 1.5 Find categories 

Working with inventory items:
* 2.1 View all items in inventory
* 2.2 Import items to inventory 
* 2.3 Add an item to inventory
* 2.4 Edit an item in inventory
* 2.5 Delete one or more items in inventory
* 2.6 Find items in inventory