# shopping-
# ShopEasy Online Shopping Cart

A console-based online shopping cart application written in Java. It includes customer registration and login, product browsing and search, cart management, coupon discounts, checkout, order history, invoices, and an admin panel.

## Requirements

- Java Development Kit (JDK) 11 or newer
- Windows Command Prompt, PowerShell, or another terminal

## Run the application

Open a terminal in the folder containing `ShoppingCart.java`, then run:

```bash
javac ShoppingCart.java
java ShoppingCart
```

On the welcome screen, choose **Register** to create a customer account, or **Login** to sign in.

## Demo administrator account

- Username: `admin`
- Password: `admin123`

Change this demo password before using the application for anything beyond a class project.

## Features

- Register customers and sign in
- Browse products by category and search by name or category
- Add items to the cart and change quantities or remove items
- Apply available coupons (`WELCOME10` and `SAVE20`, subject to minimum cart amounts)
- Calculate GST, shipping, discounts, and order totals
- Check out using cash on delivery, UPI, or credit/debit card (the program records the selected method; it does not process real payments)
- View order history and invoices, and cancel eligible orders
- Admin tools to view products, add products, restock inventory, update order status, and view a sales report
- Save application data in `shop.dat` using Java serialization

## Project files

- `ShoppingCart.java` — application source code
- `shop.dat` — saved application data, created automatically the first time the program runs
- `shop/1.png` through `shop/8.png` — screenshots showing example application output

The screenshots are in the `shop` folder. Open them individually on GitHub to view the example run.

## Notes

The program stores user and order data locally in `shop.dat`. Keep that file in the same folder when running the application if you want to retain its data. Do not upload real passwords or sensitive customer information.
