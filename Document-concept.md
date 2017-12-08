1. [Introduction](https://github.com/NotoriousD/testdoc/wiki/Document-concept#introduction)
2. [User environment](https://github.com/NotoriousD/testdoc/wiki/Document-concept#user-environment)
3. [Project overview](https://github.com/NotoriousD/testdoc/wiki/Document-concept#project-overview)
4. [Product List](https://github.com/NotoriousD/testdoc/wiki/Document-concept#products-list)
5. [Page Add list](https://github.com/NotoriousD/testdoc/wiki/Document-concept#page-add-pruduct)
6. [Page Edit list](https://github.com/NotoriousD/testdoc/wiki/Document-concept#edit-product-page)
7. [Page Contacts](https://github.com/NotoriousD/testdoc/wiki/Document-concept#page-contacts)
8. [Page Cart](https://github.com/NotoriousD/testdoc/wiki/Document-concept#page-cart)
9. [Page Checkout](https://github.com/NotoriousD/testdoc/wiki/Document-concept#page-checkout)
10. [Tast of the projects](https://github.com/NotoriousD/testdoc/wiki/Document-concept#tasks-of-the-project)
11. [Other requierments](https://github.com/NotoriousD/testdoc/wiki/Document-concept#other-requirments)




# Introduction

This document highlights a set of top-level requirements for extending the CoursesProject system and optimizing it.

## Purpose

This document is intended to determine the basic requirements for the project at the level of the user and the customer. The document-concept does not cover the technical details of the implementation and coding of the system's functions.

# User environment

The Web App as a whole and the functions to be added imply that the user uses the program daily and has a stable connection to the Internet.

# Project overview

## Capabilities of the system and their attributes

### Attributes of system functions

Each function of the system will in the future have a set of related attributes that determine the importance, complexity and level of risk for this function.

**Importance**. The attribute shows how important this function is for the product in terms of users and marketing, as well as other considerations regarding the success or convenience of the product

|Levels of importance|Description|
|------------|-------------------|
|Critical|Critical functions determine the success or failure of a project on the market, or the satisfaction of key user needs. Critical functions should be implemented first of all in the nearest version of the project.|
|Major|Important functions can affect the success of the product on the market, and are important from the perspective of the user. Such functions are implemented with high priority as early as possible.|
|Minor|Desired functions allow you to get a higher level of convenience when working with the software or make it more functional, attractive. Such functions are developed in the last place and can be excluded from the development at the request of the customer.|

**Complexity**. The attribute determines how complex the function is in terms of its implementation.

|Levels of complexity|Description|
|------------|-------------------|
|High|The implementation of the function requires the use of complex or labor-intensive technologies, which implies the development of complex algorithms.|
|Medium|Implementation requires the use of medium complexity or complexity.|
|Low|The implementation of the function does not require the use of complex and time-consuming technologies and algorithms.|

**Level of risk**. The attribute determines whether the implementation of this function in the future will or can meet the planned indicators. The level of risk varies depending on whether there is experience in developing such functions, taking into account the features of the application being developed, and how much delays or complications of development are likely due to technological and other factors.

|Levels of risk|Description|
|------------|-------------------|
|High|The implementation of the function implies the use of a new unverified technology, or implies the inclusion of conditions that complicate its operation. Also, a high level of risk is typical for tasks with insufficient input information.|
|Medium|The implementation of the function may be difficult due to insufficient input data or complexity or novelty of the approaches used.|
|Low|The implementation of the function requires the use of proven technologies and has enough information for accurate planned implementation.|

### system functions

All the system functions that are part of the Web App to develop Clew-shop listed are below.

|Function|Description|Importance|Complexity|Risk|Date|
|-----|--------|----|-----|----|----|
|Product list|Provide the user with a complete list of products.|Critical|low|Medium|15.05.2017|
|Page One product|Create a page for one product.|Critical|Medium|low|16.05.2017|
|Add product|Give the administrator the ability to add product.|Critical|Medium|Medium|18.05.2017|
|Edit Product|Give the administrator the ability to edit product.|Major|Low|Medium|18.05.2017|
|Page About us|Сreate a page to display information about us.|Major|low|low|18.05.2017|
|Page News|create a page for display news.|Major|low|low|18.05.2017|
|Page Contacts|create a form for writing wishes to the administrator.|Major|Medium|Medium|19.05.2017|
|Page Cart|Сreate a page to display all selected products.|Critical|Medium|Medium|20.05.2017|
|Page Checkout|Сreate a form for entering information about the user.|Critical|Medium|low|21.05.2017|
|Page about order|Create a page for displaying information about a successful order.|Major|low|low|21.05.2017|

# Products List

![Иллюстрация к проекту](https://github.com/NotoriousD/testdoc/raw/master/catalog.png)

This page should contain :

* Grid products
* Sorting
  * All
  * socks
  * Accessory
  * news

# Page Add pruduct

![Иллюстрация к проекту](https://github.com/NotoriousD/testdoc/raw/master/add.png)

This page should contain :

* "Name" field
* Description field
* Short description field 
* Field Price
* Field selected delivery
* Upload Image field

# Edit product page

![Иллюстрация к проекту](https://github.com/NotoriousD/testdoc/raw/master/edit.png)

This page contains the same fields as on the Add Product page.

# Page Contacts

![Иллюстрация к проекту](https://github.com/NotoriousD/testdoc/raw/master/contacts.png)

This form should contain 3 field:

* Name field.
* E-mail field. E-mail input. Must match the mask of e-mail.
* Textarea field.

# Page Cart

![Иллюстрация к проекту](https://github.com/NotoriousD/testdoc/raw/master/cart.png)

The Cart Page should contain 6 columns:

* Delete button
* Thumbnails
* Name
* Price
* Quantity(The quantity may changes.)
* Total price
* Refresh cart button
* Go to design button

# Page Checkout

![Иллюстрация к проекту](https://github.com/NotoriousD/testdoc/raw/master/checkout.png)

Checkout form should contain 10 fields:

**This fields are required.**

* Name field. Name input. Must have at least 4 characters.
* Surname field. Surname input. Must have at least 4 characters.
* E-mail field. E-mail input. Must match the mask of e-mail.
* Phone field. Phone input. Must have at least 10 charecters.
* Select Country.
* Select Region.
* Select City.
* Select Stock.

**This fiels are not required**

* Additional Information field.
* Wishes.

# Tasks of the project 
## Correcting existing errors

It is necessary to correct errors in the system that existed before version 1.1. The description of the errors is in the document error-descr.pdf.

## Add the following components

* Add shipping method:
  * Nova Poshta
  * Ukr Poshta
* Add pay method
  * cashless payments
  * LiqPay
  * Payment on delivery

# Other requirments

## Perfomance requirments

Changes in the system and modules should not reduce the performance and speed of the existing system.

## Installation and deployment requirements

The company-developer provides the installation files of the program at the request of the customer. All changes on the server side are to be deployed by the developer.










