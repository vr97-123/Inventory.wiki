Welcome to the Inventory wiki!

The Python program reads data from the text file 'inventory.txt' and prepares it for presentation to managers. A class named 'Shoes' is defined with attributes 'country', 'code', 'product', 'cost', and 'quantity', and methods 'get_cost', 'get_quantity', and 'str'. An empty list is used to store objects of the Shoes class. Functions outside the class include 'read_shoes_data', which reads data from the file, 'capture_shoes', which allows capturing of data about a shoe, 'view_all', which prints details of shoes, 're_stock', which finds and updates the shoes with the lowest quantity, 'search_shoe', which searches for a shoe from the list, 'value_per_item', which calculates the value of each item, and 'highest_qty', which determines the product with the highest quantity.

PROGRAMME DESCRIPTION:
The program is written in Python and is used to manage a Nike warehouse's stock taking. It allows the user to perform various operations on the data stored in a text file named "inventory.txt".

The program consists of two classes:

Shoes: This class represents a shoe object and has the following attributes:
country: The country where the shoe is manufactured
code: The code assigned to the shoe
product: The name of the product
cost: The cost of the shoe
quantity: The quantity of the shoes available


This class also contains the following methods:

get_cost: Returns the cost of the shoe

get_quantity: Returns the quantity of the shoe

str: Returns a string representation of the class

A list named "shoes" to store the shoe objects.


There are also several functions outside the class, which are:

read_shoes_data: This function reads data from the "inventory.txt" file, creates a shoe object with this data and appends it to the "shoes" list.

capture_shoes: This function allows the user to capture data about a shoe, creates a shoe object, and appends it to the "shoes" list.

view_all: This function iterates over the "shoes" list and prints the details of each shoe object.

re_stock: This function finds the shoe object with the lowest quantity, asks the user if they want to add to this quantity, and updates the file for this shoe.

search_shoe: This function searches for a shoe in the list using its code and returns the object.

value_per_item: This function calculates the total value of each item by multiplying the cost and quantity and prints this information on the console.

highest_qty: This function determines the product with the highest quantity and prints it as being for sale.

