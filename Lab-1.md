# Lab - 1 : Online website design using Bootstrap, jQuery and javascript.

**Name :** Murali Krishna Sai Chukka.

**Class Id :** 05

**Partner Name :** Venkatesh Ponduri.

**Partner Class Id :** 23

## Objective :  

To design a responsive online shopping website using bootstrap, jQuery and JavaScript.

## Approach : 

For online shopping website, we need so much data like images, product names, product description, and product cost. For this, we collect some data from Amazon (data like images, product details etc.,). After that, we need to store this information. we used local storage on client side and load that data when home page load. We used same local storage while registration and selected items etc., We used bootstrap for responsive web design.

## Demo : 

https://youtu.be/o5hTRqpOop8

## Source code : 

https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/tree/master/Lab_1

## Screenshots :

### Web Pages : 

**1. Homepage before login** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/1.home_page_without_login.PNG "Home page before login")

**2. Login Page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/2.login_page.PNG "Login Page")

**3. Registration Page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/3.register_page.PNG "Registration Page")

**4. Registration Page with error message** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/4.register_page_with_error.PNG "Registration Page with error message")

**5. Login Page with error message** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/5.login_page_with_error.PNG "Login Page with error message")

**6. Home Page after login** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/6.home_page_after_login.PNG "Home Page after login")

**7. Product page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/7.products_page.PNG "Product page")

**8. Item page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/8.selected_item_page.PNG "Item page")

**9. Transaction page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/9.transaction_page.PNG "Transaction page")

**10. Order page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/10.orders_page.PNG "Order page")

**11. Profile page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/11.profile_page.PNG "Profile page")

### Mobile page : 

**1. Mobile Home page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/1.mobile_home_page.PNG "Mobile Home page")

**2. Mobile Login page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/2.mobile_login_page.PNG "Mobile Login page")

**3. Mobile Registration page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/3.mobile_register_page.PNG "Mobile Registration page")

**4. Mobile Registration page with error** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/4.mobile_register_page_with_error.PNG "Mobile Registration page with error")

**5. Mobile Login page with error** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/5.mobile_login_with_error.PNG "Mobile Login page with error")

**6. Mobile Home page after login** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/6.mobile_home_after_login.PNG "Mobile Home page after login")

**7. Mobile Products page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/7.mobile_products_page.PNG "Mobile Products page")

**8. Mobile Selected Item page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/9.mobile_item_detail_page.PNG "Mobile Selected Item page")

**9. Mobile Transaction page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/10.mobile_transaction_page.PNG "Mobile Transaction page")

**10. Mobile Order page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/11.mobile_order_page.PNG "Mobile Order page")

**11. Mobile Profile page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/12.mobile_profile_page.PNG "Mobile Profile page")

## Code Explanation : 

**1. Home Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/1.Home_Html_Code.PNG "Home page Html")

* We have two menus one for web and other for mobile. If you observe the mobile home don't have a search bar on the top only the menu will display in the collapsed form. We used **"hidden-sm hidden-xs"** bootstrap classes to hide menu in mobile and table.**"hidden-md hidden-lg"** bootstrap classes to hide menu in desktop and TV.
 
* After the menu, we used a **bootstrap image carousel**. We used three images in the carousel.

* After that, we used the **bootstrap panel and thumbnail** to display today's deals.

* After today's deal panel, we kept footer where we are displaying the social websites and address.

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/2.Home_Js_Code.PNG "Home page Js")

In the home.js, we are doing the following operation.

* Loading the Initial data by using **loadInitialData()** function.

* Checking whether the user logged in or not by using **if(localStorage.getItem("loggedInUser") !== null)**.

* When user logging in, we are checking the user exists or not. If the user exists then we are storing the user in the local storage with key name **loggedInUser** else we are throwing an error.

* When user registering, we are check all details or not and password matches or not.

* When the user clicks on any product category like Phones, Mobile etc., we are storing the selected category in local storage with key **selectedCatName** and navigating the page to products page.

* When the user clicks on logout, we are clearing the local storage key **loggedInUser**.

**2. Home Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/3.Products_Html_code.PNG "Products code Html")

* In the products page, we divide the container into 2 columns (**col-sm-2 and col-sm-10**). One for displaying the price range and sorting dropdown and other to display products of the selected category.

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/4.Product_Js_Code.PNG "Products code Js")

* On loading of the products page we are getting the selected category name from local storage and then, getting all products of that category by using the function **"getProductsByCatName(itemCat)"**. 

* When user select the product then we are storing the selected product in local storage with key **selectedProduct** and then naviagting user to item.html page.



 

  
