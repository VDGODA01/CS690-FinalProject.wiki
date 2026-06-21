Welcome to the CS690-FinalProject wiki!

### Scenario
_A Day in the Life of Grace:_

> Morning:
Grace opens a small flower shop. A customer calls to order a birthday bouquet for afternoon delivery, but Grace is not sure how many deliveries are already scheduled. “I should not promise a delivery time without checking the route,” she thinks.

> Late Morning:
A florist starts making a wedding centerpiece and realizes there are not enough white roses. Grace checks the cooler, but the inventory sheet was not updated yesterday. “Flower availability needs to be tracked before accepting custom orders,” she says.

> Lunch:
A customer comes in to pick up an anniversary arrangement, but two arrangements look similar and neither has a clear label. “Pickup orders need customer names and occasion details,” Grace thinks.

> Afternoon:
A delivery driver calls because the address on an order is missing the apartment number. Grace has to call the customer while the driver waits. “Delivery orders need complete addresses before leaving the shop,” she says.

> Evening:
Before closing, Grace reviews the day. One delivery time was promised too quickly, flowers ran low during a custom order, a pickup was confusing, and a delivery address was incomplete. “We need a simple way to manage orders, flower inventory, pickups, and deliveries,” she thinks.

### Business Requirement
We create a software that helps manage orders, inventory, pickups, and deliveries for Grace's flower shop, reducing mix-ups and frustrated customers.

### Use Cases
* UC1: Input Orders
  * [FR 1.1: Display menu items](https://github.com/VDGODA01/CS690-FinalProject/issues/1)
  * [FR 1.2: Show pricing](https://github.com/VDGODA01/CS690-FinalProject/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Medium%20Priority%22)
  * [FR 1.3: Select menu item](https://github.com/VDGODA01/CS690-FinalProject/issues/3)
  * [FR 1.4: Capture customer name](https://github.com/VDGODA01/CS690-FinalProject/issues/4)
  * [FR 1.5: Capture occasion details](https://github.com/VDGODA01/CS690-FinalProject/issues/5)
* UC2: See scheduled deliveries
  * [FR 2.1: Display number of scheduled deliveries](https://github.com/VDGODA01/CS690-FinalProject/issues/6)
  * [FR 2.2: Display delivery details for each stop](https://github.com/VDGODA01/CS690-FinalProject/issues/7)
* UC3: Review available inventory
  * [FR 3.1: Display current flower inventory](https://github.com/VDGODA01/CS690-FinalProject/issues/8)
  * [FR 3.2: Update flower inventory](https://github.com/VDGODA01/CS690-FinalProject/issues/9)
* UC4: Review pickup orders
  * [FR 4.1: Display customer name on pickup order](https://github.com/VDGODA01/CS690-FinalProject/issues/10)
  * [FR 4.2: Display occasion details on pickup order](https://github.com/VDGODA01/CS690-FinalProject/issues/11)
* UC5: Review delivery orders
  * [FR 5.1: Display delivery address for each order](https://github.com/VDGODA01/CS690-FinalProject/issues/12)
  * [FR 5.2: Flag incomplete addresses](https://github.com/VDGODA01/CS690-FinalProject/issues/13)

## Non-Functional Requirements
* [NFR: Data Integrity](https://github.com/VDGODA01/CS690-FinalProject/issues/14)

## Constraints
* The UI will be console-based
* You have to use dotnet latest version (10 currently)

## Prototype
* [View Prototype](https://github.com/VDGODA01/CS690-FinalProject/wiki/Prototype)

## Prioritization
Input Orders is prioritized first because every other use case needs the order data to exist before it can work. You can't review pickups, deliveries, or check inventory usage if no orders have been entered yet. This is a predecessor relationship — Input Orders has to come before everything else. Within Input Orders, selecting an item and capturing the customer's name were high priority because the order cannot be completed without that info.

Review Available Inventory and Review Delivery Orders were also high priority because they prevent the biggest problems from Grace's day. Inventory tracking stops her from accepting an order she can't actually fulfill, and address checking stops a delivery driver from having to wait on a missing apartment number.

See Scheduled Deliveries was also high priority since Grace needs to know her delivery load before she promises a time to a customer, which directly relates to the problem she ran into in the morning.

Showing item prices was medium priority since it's helpful but not required to finish an order. Review Pickup Orders was medium priority. A pickup mix-up is annoying but doesn't cost as much time or money as an incomplete delivery.

Capturing occasion details was low priority since it's just extra info, not something that blocks the order from being placed.