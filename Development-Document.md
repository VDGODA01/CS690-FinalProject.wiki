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
       Program.cs                - Main application code
       GracesFlowerShop.csproj   - Project configuration file
       .gitignore                - Specifies files excluded from version control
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
```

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
