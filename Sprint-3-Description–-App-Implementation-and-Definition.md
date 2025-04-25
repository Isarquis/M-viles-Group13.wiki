# List of all the features

## Flutter - iOS
 
Natalia Ricaurte - Features

*  Product list:Display of all available products, Filtering by category and product type, Search functionality,Product details

* Authentication: Email/password-based login and registration with validation, Firebase Auth integration, Session persistence and logout|

* Home Page: Personalized product recommendations based on search history, Horizontally scrollable list showing latest product entries, Local search suggestions and filtering, Search terms stored for recommendations.

David Zamora - Features

Nicolas Riveros - Features


## Kotlin - Android


# Eventual Connectivity Strategy Design

## Flutter - iOS - David Zamora, Natalia Ricaurte, Nicolas Riveros

### **POOF**

We identified a performance point of failure in the widget where the product list is defined, specifically in the _loadProducts function. The app is requesting all products from the database, regardless of their availability status, and then filtering them in the client-side to keep only those marked as "available". This results in unnecessary data being transferred and processed, which can impact both network usage and memory consumption on the user’s device.

The issue arises because the Firestore query does not include any filtering criteria, so it retrieves all documents in the collection. This is inefficient, especially as the database grows over time, because it transfers a large volume of irrelevant data that must then be filtered in memory on the client side.
Filtering code:

![image](https://github.com/user-attachments/assets/e9368e2c-8790-4ae4-bba4-3dedd548c2a8)

Current DB access:

![image](https://github.com/user-attachments/assets/ec5e43e8-2667-4f50-ae65-c48cac6289cb)

To fix this performance issue, the query should be optimized to retrieve only products with "available" status directly from Firestore. This reduces both network usage and client-side processing, significantly improving performance.

![image](https://github.com/user-attachments/assets/cd45d289-1da3-48ff-a658-36a2ebf61513)

### **POOF:** Homepage & Product List, No Offline Fallback When Fetching Products

In the _loadProducts() method (used in HomePage and ProductList), the app fetches all products from Firestore every time the screen is rendered. However, it doesn’t implement any kind of fallback or recovery in case the device is offline or loses connection, there’s no error message or user feedback indicating that connectivity is the issue.

<img width="519" alt="Captura de pantalla 2025-04-23 a la(s) 7 41 09 a m" src="https://github.com/user-attachments/assets/1b6a32ee-dd8c-4cf1-b1f7-133daee8cc65" />

**Scenario Handled**

1. User launches the app with no internet.

2. User navigates to HomePage or ProductList and loses connection mid-session.

3. Firestore response times out due to poor network.

**Connectivity Strategy **


### **POOF:** Login/Auth

**Event Description**

When the user attempts to log in or register through Firebase Authentication and the internet connection is lost (the device enters airplane mode), the app initially accepted the login attempt without providing feedback. The operation silently failed, with no visual indicators (such as loading spinners) or user-facing error messages. As a result, users remained on the login page with no indication of whether their request was processed, failed, or queued.

**System Response (Before Improvements)**

<img width="549" alt="Captura de pantalla 2025-04-23 a la(s) 7 35 41 a m" src="https://github.com/user-attachments/assets/bab976ec-f8c3-4936-b302-869cf4357374" />

### **POOF:** Homepage - Recently Added Products on Home

The homepage displays a list of “Recently Added” products. These are calculated from _allProducts loaded via _loadProducts(). If there is no connection, _allProducts will be empty (or null), and the "Recently Added" section will be blank, potentially causing layout issues or bad UX. Like we see in the code But it doesn’t account for the case where _allProducts is empty because Firestore couldn’t load.

<img width="329" alt="Captura de pantalla 2025-04-23 a la(s) 7 49 06 a m" src="https://github.com/user-attachments/assets/a6b8d012-6884-44d5-a222-a76eb6c2457d" />



## Kotlin - Android

# Business questions (BQ)

# Local storage strategies

## Flutter - iOS

## Kotlin - Android

# Multi-threading strategies

## Flutter - iOS

## Kotlin - Android

# Caching strategies

## Flutter - iOS

## Kotlin - Android

## Milestone and issues 
https://github.com/Isarquis/M-viles-Group13/milestones

# Kanban Board

## Ethics Video
