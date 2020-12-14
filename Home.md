Welcome to the ICTPM-BoiValley wiki!
[BoiValley - SRS](https://drive.google.com/file/d/1d5UqMWd9-qWhwffofHMSoCz4Mv-sIZXU/view?usp=sharing)


# 1 Introduction
## 1.1 Purpose
This web application is made for reusing the unused books. In university, students buy
new books in every semester. But after the semester the books become useless for them.
But the same books are important for the Junior students. Through this application
students can buy and sell their university books. The admin of the application transfer
the book from the seller to buyer.
## 1.2 Intended Audience and Reading Suggestions
University Students are the main user of this application. In upcoming version book
shopkeeper can also use the application.
## 1.3 Project Scope
This website create a scope for the university students to buy and sell their books and
at the same time the books are also reused.
In the upcoming version it will also be helpful for the book shopkeepers.



# 2 Overall Description
## 2.1 User Classes and Characteristics
BoiValley has basically 2 types of users and admin.

• Buyer

• Seller

## 2.2 Product Functions
BoiValley is a web application where university students can buy and sell their books.
The basic function of the application is dened as

• Upload the book for selling.

• Order book to buy.

Before using the main function of the software users have to be registered with the
following details
Name, Email, Phone, Password, Department, Image,
After register he/she can update his prole,change password,post a book for sell and
order a book to buy.

When uploading a book for sell the book should contains these details - book-name,
author-name, description(optional),price, condition,display-image, extra-images
After uploading the book , admin will check the book in website. If he accept the book
, the book will be shown in the website and anyone can buy the book.

If someone buy any book , admin will be notied. Admin will conrm the purchase.
Then he will take the book from the seller and give it to the buyer. If admin or buyer
nd any mismatch in the book he can discard the purchase.

In the purchase process admin rst buy the book from the seller. He will buy the book
for 10tk less then the actual price. This 10tk is for service charge. When admin give the
book to the buyer he will take the full money from the buyer.

## 2.3 Operating Environment
This is a web application. To use this application internet is required.

## 2.4 Design
First step is to login or register.After successful login or register user will redirect to dash-
board.
Dashboard contains how many book user posted, how many book he bought and how
many book he sold.
For selling a book user has to upload the book. It has two steps.

• From Fill Up Process with book details

• Admin confirmation
***

After uploading the book admin can accept or delete the book. If admin accept the
book, the book will be visible in the website. 
For buying a book user has to click buy the book button. When any user buy any
book the book immediately disappear from the website and a notication will send to
the admin and the owner of the book. 
When admin get any notication that someone wants to buy any book, he will conrm
the purchase. Book and money transaction has two steps.

• Get the book from the seller. Give money from admin. Admin will give 10tk less
then the price. This 10tk has taken as service charge.

• Give book to the buyer and get the full price money.
User can track his purchase. When a book is sold the status of the book is changed.
When the purchase is complete the status of the book has changed again.
Admin panel has many task to do.

• Manage User - create, update, delete, activate, deactivate

• Manage Books - update, delete, enable, disable

• Manage Purchase - conrm by seller, conrm by buyer, get the book from seller,
give the book to buyer, purchase complete.

Admin can also view the full details of the application such as how many users, how
many books, which user has buy which book, which user sells which book, how many
book has bought buy a user, how many books has sell buy a user.


# 3 System Features
BoiValley is a book buying and selling web software. So the main art of this product is
to buy and sell books..
## 3.1 Description and Priority
BoiValley has features that are main and also some are sub. But all the feature is
necessary for this software.
The features are given below -
1. Login/Registration : To use this application user has to register with the necessary
details.
2. Prole Manage : User can manage their prole. They can update their info, change
password.
3. Book Manage : User can upload any book for sell with the necessary details. After
uploading the book admin will review the book. User can also update book details
and delete any book.
4. Search Book : Book search can be done using title, author price, department and
year. Auto suggestion will be given after given any key in the search bar.
5. Buy Book : For buying any book user must be authenticated. When a book is
bought a notication will be given to the seller as well as admin.
## 3.2 Coding Requirements
The BoiValley website is being build on Laravel framework, php language, html, css,
bootstarp, JavaScript, JQuery and MySql.

Back-End - Laravel framework, php language

Font-End - html, css, bootstarp, JavaScript, JQuery

Database - MySql.

IDE - VsCode



# 4 Other Nonfunctional Requirements
## 4.1 Performance Requirements
BoiValley will be used for buying and selling books. So for more interaction Laravel,
JQuery and MySql is used.
## 4.2 Security Requirements
No one without registered users can inter to the website. One particular user of a section
only can perform his/her particular actions.
## 4.3 Software Quality Attributes
In the development phase also testing and conferences of users is been continued. So
that the quality of the software is been maintained and all the requirements are been
fullled.
Database, logical and also UI test is required. To ensure the the quality of the application
these things are required -
• Best performance of the website.
• Book quality should be high.
• Book transaction should be as early as possible.
## 4.4 Business Rules
The owner of BoiValley can earn money but the quality of the service should be as good
as possible. Owner can only take money from the book seller and he can only charge
not more than 10 tk.


## 5 Other Requirements
BoiValley needs maintenance as it is a long process software. It will need re-factoring
and further the requirements can be changed as the eld is changing frequently.
A professional admin and some other helper people are required to maintain the full
system. This is not only a online platform but also a oine system. Some things like
book and money transaction has to done manually in oine. So some helping hand is
required.
***

***

***
