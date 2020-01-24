Welcome to the DealerOnCodingTest wiki!

I'll include a brief explanation of my design and assumptions for this problem on this page. 


**Project Type:** WPF Application - to provide the user an interface for inputting items into their cart and viewing their receipt information.

**Data Objects** I decided to create two basic data objects to add structure to my solution; 
1. StoreItem.cs - includes item category, description, quantity, price and addedOn time stamp information associated to a given store item.
2. StoreItemCategory.cs - Includes category name, flags for if the basic sales tax and import tax are applicable to the given category, and the rates for both. I added rate fields to future-proof the solution in the event the tax rates were to change.

**Helper Classes** I built a helper class for each of my two data objects to handle business logic.

**User Input - Item Categories** 
Upon project initialization, I'm generating store item categories and populating them into the Item Category combobox control. I did this to reduce the number of potential edge cases around the user entering in an invalid category, and also to ensure the proper taxes are being applied to the given item being keyed in. 

**Color Scheme** I grabbed the hex color codes off of the DealerOn.com website for the form background. Besides, they're Detroit Tigers colors! 👍 


