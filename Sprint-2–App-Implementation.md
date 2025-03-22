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
![Data Source](https://github.com/user-attachments/assets/0f3ba86d-8b2a-431a-94bf-8e96dd7cc6b5)



# 3. Architectural Design (AD) 
## Component Diagram - Flutter
![image](https://github.com/user-attachments/assets/111392d7-cc43-4607-9f16-ba387a30b8e9)

**1.	Three-Layer Modularization:**
**Rationale:** The architecture follows a clear separation into three layers: Presentation, Business Logic, and Data. This promotes clean separation of concerns, improves code readability, and facilitates maintenance and feature expansion.

**2.	Monolithic Architecture:**

**Rationale:** All three layers are contained within a single Flutter application (monolith). This provides faster development, simpler deployment, and easier debugging compared to distributed architectures. Scalability is achieved through the distribution platform (App Store, Google Play) and the external services used (e.g., Firestore, Stripe).

**3.	Architecture Attributes:**

**Scalability:**
The app’s scalability relies on the distribution platform (e.g., App Store, Google Play) and external services (e.g., *Firestore, Stripe). The Flutter app itself runs on the user’s device and does not scale horizontally like a backend system. Scalability primarily occurs at the backend level, where services like Firestore or Stripe handle increased load and traffic.

**Flexibility:**
Modular structure allows easy integration of new services or replacement of existing backends without major changes to the app’s architecture.

**Maintainability:**
Clear separation into layers ensures that each part (UI, business logic, data) can be updated and maintained independently.

**Modularity:**
The system is organized by domains (Products, Users, Bids, Transactions), improving clarity and reducing coupling within the monolithic structure.

**Security:** 
By separating the presentation, business logic, and data layers, the architecture enhances security. Sensitive data can be isolated in the data layer, and access can be controlled.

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

