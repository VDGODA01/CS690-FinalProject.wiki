### Prerequisites
Before running the application, make sure you have the following installed:
* Git - https://git-scm.com/install/
* .NET 10 SDK - https://dotnet.microsoft.com/en-us/download

To verify .NET is installed, run the following command in your terminal:
``` dotnet --version ```

It should display version 10 or higher.

***

### Steps to Run the Application
1. Clone the repository
```
git clone https://github.com/VDGODA01/CS690-FinalProject.git
```

2. Navigate to the project folder
```
cd CS690-FinalProject/GracesFlowerShop
```

3. Run the application
```
dotnet run
```

The application will launch in your terminal and display the main menu.

***

### Expected Output
When the app runs successfully in your terminal, you should see:
```
Grace's Flower Shop!
 
What would you like to do?
1. Input Orders
2. See Scheduled Deliveries
3. Review Available Inventory
4. Review Pickup Orders
5. Review Delivery Orders

Enter option number: 
```
***

### Troubleshooting
If you are using Mac, you may see the following error: "invalid active developer path"

If you see the following error when running git commands:
``` xcrun: error: invalid active developer path ```

Run the following command to fix it:
``` xcode-select --install ```

A popup will appear - click Install. Once complete, retry the deployment steps and the code will run successfully.