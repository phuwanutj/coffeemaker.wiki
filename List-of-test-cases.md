| ID | Name | Description | Requirement ID |
| -- | ---- |------------ | -------------- |
| 1 | testAddRecipe() | Test adding recipe when the recipe is valid. | UC2 |
| 2 | testAddRecipeWithDuplicateRecipe() | Test adding duplicated recipe. | UC2 |
| 3 | testDeleteRecipe() | Test deleting a recipe. | UC3 |
| 4 | testDeleteRecipeThatDoesNotExist() | Test deleting a recipe that does not exist. | UC3 |
| 5 | testEditRecipe() | Test editing a recipe. | UC4 |
| 6 | testAddInventoryWithValidValue() | Test adding inventory when all values are valid. | UC5 |
| 7 | testAddInventoryWithInvalidCoffeeValue() | Test adding inventory when coffee value is invalid. | UC5 |
| 8 | testAddInventoryWithInvalidMilkValue() | Test adding inventory when milk value is invalid. | UC5 |
| 9 | testAddInventoryWithInvalidSugarValue() | Test adding inventory when sugar value is invalid. | UC5 |
| 10 | testAddInventoryWithInvalidChocolateValue() | Test adding inventory when chocolate value is invalid. | UC5 |
| 11 | testCheckInventory() | Test if the inventory has been update correctly after setting new inventory value. | UC6 |
| 12 | testMakeCoffeeWithValidInput() | Test purchase of beverage when the input is valid. | UC7 |
| 13 | testMakeCoffeeWithNoRecipe() |  Test purchase of beverage when there is no recipe. | UC7 |
| 14 | testMakeCoffeeWithNotEnoughInventory() | Test purchase of beverage when inventory is not enough. | UC7 |
| 15 | testMakeCoffeeWithNegativePrice() | Test purchase of beverage when amount paid is negative. | UC7 |
| 16 | testCheckInventoryAfterPurchase() | Test if the inventory has been update correctly after purchase of beverage. | UC6 |
| 17 | testEditRecipeThatDoesNotExist() | Test editing a recipe that does not exist. | UC4 |
| 18 | testAddChocolateWithNegativeValue() | Test adding chocolate when the value is negative. | UC5 |
| 19 | testAddChocolateWithAlphabetAsValue() | Test adding chocolate when the value is alphabet. | UC5 |
| 20 | testAddCoffeeWithNegativeValue() | Test adding coffee when the value is negative. | UC5 |
| 21 | testAddCoffeeWithAlphabetAsValue() | Test adding coffee when the value is alphabet. | UC5 |
| 22 | testAddMilkWithNegativeValue() | Test adding milk when the value is negative. | UC5 |
| 23 | testAddMilkWithAlphabetAsValue() | Test adding milk when the value is alphabet. | UC5 |
| 24 | testAddSugarWithNegativeValue() | Test adding sugar when the value is negative. | UC5 |
| 25 | testAddSugarWithAlphabetAsValue() | Test adding sugar when the value is alphabet. | UC5 |
| 26 | testMakeCoffeeWithNotEnoughCoffee() | Test purchase of beverage when coffee is not enough. | UC7 |
| 27 | testMakeCoffeeWithNotEnoughMilk() | Test purchase of beverage when milk is not enough. | UC7 |
| 28 | testMakeCoffeeWithNotEnoughSugar() | Test purchase of beverage when sugar is not enough. | UC7 |
| 29 | testMakeCoffeeWithNotEnoughChocolate() | Test purchase of beverage when chocolate is not enough. | UC7 |
| 30 | testMakeCoffeeWithValidRecipeAndVerifyInvoke() | Test purchase of beverage with valid recipe and verify the number of invokes for each method. | UC7 |
| 31 | testMakeCoffeeWithNotEnoughInventoryAndVerifyInvoke() | Test purchase of beverage when the inventory is not enough and verify the number of invokes for each method. | UC7 |
| 32 | testMakeCoffeeThenCheckTheInventoryAndVerifyInvoke() | Test purchase of beverage, check if the inventory is updated correctly and verify the number of invokes for each method. | UC7 |
| 33 | testMakeCoffeeWithNotEnoughMoneyAndVerifyInvoke() | Test purchase of beverage when the money is not enough and verify the number of invokes for each method. | UC7 |