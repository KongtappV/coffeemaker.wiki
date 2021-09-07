|Test ID| Test Name  | Description |
|:----:| :-----------------------------: | :------------------------------------: |
|TC01| testAddRecipe |Add one new recipe.|
|TC02| testAddRecipeSameName |Add two recipe with same name.|
|TC03| testAddRecipeUniqueName |Add two recipe but different name.|
|TC04| testAddRecipeMax |RecipeBook should be able to keep only 3 recipe at once. (Add 4 new recipe)|
|TC05| testDeleteRecipe |Add a recipe, then delete a recipe from the book.|
|TC06|testDeleteRecipeEmpty |Delete recipe at index 0 while not any adding new recipe. (empty book)|
|TC07|testDeleteRecipeOutOfBound |While RecipeBook can keep only 3 recipe at once, try to delete 5th recipe.|
|TC08| testEditRecipe |add a recipe then edit it, check if that book is edited or not.|
|TC09| testEditRecipeOutOfBound |add a recipe then try to edit 5th recipe.|
|TC10| testEditRecipeName |add a recipe then edit it and check if the name is change correctly.|
|TC11| testAddInventory |Add coffee, milk, sugar and chocolate and checkInventory() to see if the result is correct.|
|TC12| testAddInventoryCoffeePositive |add inventory, set parameter of coffee as positive integer.|
|TC13| testAddInventoryCoffeeNegative |add inventory, set parameter of coffee as negative integer.|
|TC14| testAddInventoryMilkPositive |add inventory, set parameter of milk as positive integer.|
|TC15| testAddInventoryMilkNegative |add inventory, set parameter of milk as negative integer.|
|TC16| testAddInventorySugarPositive |add inventory, set parameter of sugar as positive integer.|
|TC17| testAddInventorySugarNegative |add inventory, set parameter of sugar as negative integer.|
|TC18| testAddInventoryChocolatePositive |add inventory, set parameter of chocolate as positive integer.|
|TC19| testAddInventoryChocolateNegative |add inventory, set parameter of chocolate as negative integer.|
|TC20| testAddInventoryZero |add inventory, set all parameters as 0.|
|TC21| testCheckInventory |check if the output of checkinventory() is correct as intented.|
|TC22| testUseIngredient |check if after makecoffee(), the ingredient use in inventory is correctly deducted.|
|TC23| testMakeCoffee |check if the change after the payment is calculated correctly. pay more than cost|
|TC24| testMakeCoffeeNotEnoughMoney |check if the change after the payment is calculated correctly. pay less than cost|
|TC25| testMakeCoffeeNegativeMoney |Amount of money pay in makeCoffee() as negative integer.|
|TC26| testMakeCoffeeOutOfBound |try to order beverage out of bound (100th Position).|
|TC27| testMakeCoffeeNoIngredient | try to make coffee that uses ingredient exceed the amount in inventory.|
|TC28| testMakeCoffeeNullRecipe | try to make coffee when you didn't add any recipe.|
|TC29| testAddCoffeeString | add inventory, set parameter of coffee as string |
|TC30| testAddMilkString |add inventory, set parameter of milk as string.|
|TC31| testAddSugarString |add inventory, set parameter of sugar as string.|
|TC32| testAddChocolateString |add inventory, set parameter of chocolate as string.|
|TC33| testEditNullRecipe | try to edit recipe when you didn't add any recipe. |