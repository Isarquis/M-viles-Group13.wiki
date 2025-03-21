# 1. Business Questions (BQs) 
## Implemented Business Questions
### ProductList View - Natalia Ricaurte

| Business Question | Type   | Rationale|
|-------------|--------|------------|
| How much time does it take for the material list to be available for users? Is it under 100ms on average?   | 1 | Measures system performance and ensures fast query response time for a seamless user experience in the product list. |
| How does the app handle multiple users searching for the same material simultaneously?                     | 1 | Evaluates system scalability when users use search and filter features in the ProductList screen.                 |
| How easy was it for you to find the product you were looking for? Did it take more than 5 seconds?          | 2 | Measures efficiency of search/filtering mechanisms inside the ProductList screen to identify UX improvements.     |

### ProductDetail View - David Zamora
| Business Question | Type  | Rationale|
|-------------|--------|------------|
| How many steps did you go through before completing a purchase? Did you feel any were unnecessary?    | 2 | The detail screen is one of the main steps before checkout, helping us track user drop-off or friction points. |
| Which listing attributes (images, descriptions, seller rating) impact purchase decisions the most?    | 5 | The detail view contains images, descriptions, and price; this allows analysis of which attributes users value.|
| Which marketplace features (filters, entrepreneurship, messaging) are used the most and the least?    | 3 | From this screen, we can track how often users interact with "Rent", "Buy Now", or "Place a Bid" options.      |

### MainPage View - Pablo Méndez

| Business Question | Type   | Rationale|
|-------------|--------|------------|
| How much time does it take for the material list to be available for users? Is it under 100ms on average?   | 1 | Measures system performance and ensures fast query response time for a seamless user experience in the product list. |
| How does the app handle multiple users searching for the same material simultaneously?                     | 1 | Evaluates system scalability when users use search and filter features in the ProductList screen.                 |


# 2. Analytics Pipeline (AP)
# 3. Architectural Design (AD) 
## Component Diagram
![UI Components](https://github.com/user-attachments/assets/7a05fa88-578c-446a-9772-606848e6c82c)
**1. Three Tier Architecture:**
Rationale: Clear separation between presentation, business logic, and the data layer.
These allowing components to evolve independently and promotes clean separation of concerns.

**2. Services:**
Rationale: Components are organized by domain like products, users, bids, transactions rather than technical function.
Team can work on different domains independently, and changes to one domain minimize impact on others.

**3. Architecture Attributes:**

**Scalability:** The architecture is designed to scale horizontally. Each microservice can be scaled independently based on the load and demand. This ensures that the application can handle increased traffic and data volume without compromising performance.

**Maintainability:** By separating concerns into different layers and services, the codebase becomes more manageable. Each service can be developed, tested, and deployed independently, reducing the complexity of the overall system and making it easier to maintain and update.

**Flexibility:** The use of microservices and a three-tier architecture allows for greater flexibility in technology choices. Different services can use different technologies and frameworks best suited for their specific requirements. This also allows for easier integration of new features and technologies in the future.

**Resilience:** The architecture is designed to be resilient to failures. By isolating services, a failure in one service does not necessarily impact the others. This improves the overall reliability and availability of the application.

**Security:** By separating the presentation, business logic, and data layers, the architecture enhances security. Sensitive data can be isolated in the data layer, and access can be controlled through well-defined APIs and security protocols.

## Deployment Design

### **Mobile Clients:**

* **iOS Application(Flutter):** Developed with flutter, this app runs iOS devices and communicates with backend and storage services.

* **Android Application (Kotlin):** Natively developed in Kotlin, this app runs on Android devices and also interacts with the same backend and storage services.

### **Backend Services:**

* **Cloud Firestore:** acts as the real-time database, storing and synchronizing structured app data such as user information, products and transactions.

* **Cloud Fucntions:** Contains the business logic, allowing functions to be executed in the cloud in response to events, such as placing bid or managing transactions.

### **Image Storage:**

* **AWS S3 Bucket:** Securely stores images and other multimedia files uploaded by users. The mobile app access this storages to upload and download multimedia.

### **Rationale**

* **Cloud-Native Architecture:** by utilizing services like Firebase and AWS S3, the app benefits from the scalability and flexibility of the cloud, reducing the need to manage a difficult infraestructure.

* **Serverless Architecture:** there is no need for dedicated servers for business logic, simplifying the maintenance.

* **Distributed Storage:** separating storage of structured data from multimedia file storage optimizes performances and efficiency in handling types of data.


## Design and Architecture Patterns

* **MVVM architecture:** it provides a clear separation of concerns between the user interface and business logic, making the codebase more modular and easier to maintain. By isolating the ViewModel, it allows for reusability across different views, reducing code duplication and promoting efficient code reuse. Additionally, MVVM enhances testability by enabling the ViewModel to be tested independently of the view, facilitating the creation of unit tests for both business and presentation logic.

* **Repository Pattern:** abstracts the data access layer, providing a clean separation between business logic and data access code. This makes the application more maintainable and testable (Firestore). It improves code readability and maintainability, easier to mock repositories for unit testing.

* **Service Layer Pattern:** encapsulates business logic, promoting code reuse and making the application easier to manage. It interacts with the repository layer to perform CRUD operations and other business processes. Allows consistent application of business rules across multiple controllers.

* **Strategy Pattern for Payment Gateway:** The strategy pattern allows the application to handle different payment methods and processors efficiently. This flexibility is crucial for integrating multiple payment options and adapting to different payment providers. Flexibility to add new payment methods without modifying the core logic.



# 4. Implemented Features (IF)

https://drive.google.com/file/d/1rij_Q6hYZU0AKEn9HRdewbJ1BzahEju1/view?usp=sharing 

## 1. Product listing Natalia Ricaurte
<img width="372" alt="image" src="https://github.com/user-attachments/assets/6fb147c7-7fbe-49f6-afa3-fb7c9a44c42f" />

## 2. Product details and bids David Zamora
<img width="359" alt="image" src="https://github.com/user-attachments/assets/08c3b6c8-cb2f-479e-8044-b7766f4c9745" />
<img width="378" alt="image" src="https://github.com/user-attachments/assets/78ac644d-fef9-4e6f-b61c-11e4f66eddf7" />
<img width="361" alt="image" src="https://github.com/user-attachments/assets/a055c49b-00d7-4a08-823b-acecd68e74cd" />

## 3. Main Page Pablo Méndez
![image](https://github.com/user-attachments/assets/abb696bd-6803-4911-85b7-f91ae61bccb6)

# Kanban Board
https://sharing.clickup.com/9013611725/b/h/4-90133350236-2/9a79c7bf2a0ca47

# Ethics Video
https://youtu.be/3sqAOs3d7eE

