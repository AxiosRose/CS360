# CS 360 – Mobile Architecture and Programming

## Inventory Manager Application

### Application Requirements and Goals

The goal of my application was to provide users with a simple and effective way to manage their inventory. The application allows users to create an account, log in, add inventory items, update quantities, search for items, and remove items that are no longer needed. It also provides optional SMS notifications when an item reaches zero stock.

### User-Centered Interface Design

The application required a login and registration screen, an inventory grid, an item details screen, and screens for adding and editing inventory items. I focused on keeping the interface organized, consistent, and easy to navigate. I incorporated clearly labeled buttons, search functionality, and quantity adjustment controls to make inventory management more efficient. These design choices were successful because users could perform common tasks without having to navigate through unnecessary screens.

### Coding Approach

I developed the application using Java and XML in Android Studio, with SQLite for persistent data storage. I approached development incrementally by breaking the application into smaller components and implementing individual features before integrating them. Separating the user interface, database operations, authentication, and notification functionality made the code easier to maintain and troubleshoot. This approach can be applied to future projects by making larger development tasks more manageable.

### Testing and Functionality

I tested the application using Android Studio emulators. My testing included account creation, login, adding and deleting inventory items, updating quantities, data persistence, and account-specific inventory access. I also used two emulators to verify SMS delivery when an item's quantity reached zero.

Testing revealed the importance of handling Android permissions correctly and ensuring that SMS notifications were triggered only when the inventory quantity transitioned to zero. I also verified that inventory management remained functional when SMS permissions were denied. This process helped identify potential issues that could otherwise negatively affect the user experience.

### Innovation and Overcoming Challenges

One of the biggest challenges I encountered was implementing and testing SMS notifications. I had to troubleshoot permission settings, configure two Android emulators, and verify that notifications were delivered under the correct conditions. Working through these challenges improved my understanding of Android permissions, event-driven programming, and the importance of testing different user scenarios.

### Demonstration of Knowledge and Skills

I believe I was particularly successful in implementing the SQLite database and connecting it to the application's inventory management features. Creating persistent, account-specific inventory records allowed me to demonstrate my understanding of database integration, user authentication, and mobile application development. This project helped me understand how individual components work together to create a functional application and gave me valuable experience that I can apply to future mobile development projects.
