# Filter products
This is a very useful functionality for the final users, as it will help them to search for products by category, price range, brand, and name. These filters save time when the user is looking for something specific.

This functionality starts in app/Http/Controllers/ProductsController.php (line 14):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/951a1beb-a7bc-4fa8-848b-76c2304f74c6)

It continues in app/Models/Product.php (lines 151 - 180):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/c0797447-fa9d-4e1d-a09a-39d83a18657c)

And it's rendered in resources/views/product/index.blade.php (lines 23 - 84):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/8632f306-03cf-487f-bfdd-b6f5a005840b)

# Top selling products
This functionality shows the user which are the 5 best-selling products in the shop, and which are likely to be liked by the user.

The filter for looking at these products is in app/Models/Product.php (lines 146 - 149):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/42b5e19e-4628-4508-abf2-4e90315e8a1a)

This function is called in app/Http/Controllers/HomeController.php (line 12):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/84ba078b-1c0a-49be-a0ae-8ae92fa4cf32)

And it's render in resources/views/home.blade.php (lines 51 - 126):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/48be5474-57da-461f-98d9-392abc24ab23)

# Filter orders
This is a very useful feature for the final users, as it will help them to search through the orders that they have, they just have to fill in a date (it can be a range, a since, or an after).

The filter for looking at an order by date is in app/Models/Order.php (lines 69 - 83):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/6cc09b66-dea0-4cf3-9479-2ad21b22df0e)

This function is called in app/Http/Controllers/OrdersController.php (lines 101 - 116):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/f6a5df3b-3cd5-472d-8b51-a1e9b9b0e2ec)

And it's rendered in resources/views/order/index.blade.php (lines 3 - 30):
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/f3f65c68-2f66-4432-a7d1-82fa3e24becf)

# Challenges functionalities
This is a set of functionalities where an administrator can post challenges to a specific category (like buying 5 products from the sports category), and these challenges have a maximum number of users and a reward (coins). End users are provided with a page where they can see the challenges that are undone, done, and in progress.

These functionalities are implemented among a lot of files, here are some of them:

app/Models/ChallengeUser.php
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/d2abaf79-0125-4934-9a43-b73ed0fde00d)

app/Http/Controllers/ChallengesController.php
![image](https://github.com/LuisaMG01/Laravel-PixelPlace/assets/101935784/f4818db6-53ed-4e96-b636-9b5d126c619b)
