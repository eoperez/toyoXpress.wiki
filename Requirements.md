# User Stories
> 1. As store manager I should be able to manage my inventory, apply prices based, generate barcode labels, and locate any item in the store using a shelf label.

> 2. As store employee I should be able to find an item to an order and complete a sell operation.

# High level requirements
1. System must authenticate users and authorized based on: a) store manager b) store employee.
1. System should have a setting page to configure as minimum: languages and store branding.
1. Store manager must be able to add "categories" to classify inventory items. Categories must have a name and visible id.
1. Store manager must be able to manage inventory items. Items must have:
> * Number (Unique/indexed)
> * Name (text)
> * Description (long text)
> * Category (from categories)
> * Cost (currency)
> * Price table: a) Discount % (number), B) Suggested price (currency) C) Margin (number) 
1. Store manager should be able to import items using a tab delimited flat file like:

`
NUMBER   NAME   DESC   CAT   COST

A000122-22   Oil cap Oil cap for Tundra 2007   Engine Parts   10.00
`


# Use Cases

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