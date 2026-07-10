### Tech Stack
* Language: C#
* Framework: .NET 10
* Platform: Console-based application
* Version Control: GitHub

***

### Architecture Overview
The application follows a layered architecture and is built as a monolithic console application.
* Presentation Layer - handles all console input and output (main menu, flower menu display)
* Business Layer - handles the core logic (order input, pickup/delivery flow, order storage)

For a visual overview of the architecture, see the [Architecture](https://github.com/VDGODA01/CS690-FinalProject/wiki/Architecture) section of the repository.

***

### Project Structure
```
CS690-FinalProject/
   GracesFlowerShop/
       Program.cs                     - Main application code
       Order.cs                       - Represents a single customer order
       OrderManager.cs                - Manages the collection of orders
       DeliveryManager.cs             - Manages delivery stops
       InventoryManager.cs            - Manages flower inventory stock levels
       GracesFlowerShop.csproj        - Project configuration file
   GracesFlowerShop.Tests/
       FlowerShopTests.cs             - Unit tests for all 3 classes
       GracesFlowerShop.Tests.csproj  - Test project configuration file 
   GracesFlowerShop.slnx              - Solution file
   .gitignore                         - Specifies files excluded from version control
```

***

### Code Structure
The code is organized into static methods:
```
   Method                               Purpose
ShowMainMenu()              Displays the main navigation menu
ShowFlowerMenu()            Displays available flower items and prices
HandleInputOrder()          Manages the full order input flow
GetOrderType()              Handles pickup/delivery selection with input validation
ShowScheduledDeliveries()   Displays all scheduled deliveries and stop details
ShowPickupOrders()          Displays all pickup orders with customer and occasion details 
ShowInventory()             Displays current flower inventory and allows manual updates
ShowDeliveryOrders()        Displays delivery orders and flags incomplete addresses

   Class                                Purpose
Order                       Represents a single customer order with properties and summary method
OrderManager                Manages the collection of orders and provides order retrieval methods
DeliveryManager             Manages delivery stops and provides delivery retrieval methods
InventoryManager            Manages flower inventory stock levels
```

***

### Testing
The project uses xUnit for unit testing. To run the tests: ``` dotnet test ```
Make sure you are in the root of the repository before running the tests.

The tests are located in the GracesFlowerShop.Tests project. Order, OrderManager, and DeliveryManager classes are all tested within this project.

***

### Setting up the Development Environment
Prerequisites:
* A GitHub account with access to the repository
* .NET 10 SDK installed

Steps:
1. Open in GitHub Codespaces
Go to the [repository](https://github.com/VDGODA01/CS690-FinalProject), click the green Code button, select the Codespaces tab, and click Create codespace on main. This will clone the repository and set up the environment in your browser.

2. Navigate to the project folder in the Codespaces terminal
```
cd GracesFlowerShop
```

3. Run the application
```
dotnet run
```
