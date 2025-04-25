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

### **POOF:** Login/Auth

**SCENARIO BEFORE IMPROVEMENTS**

**Event Description**

When the user attempts to log in or register through Firebase Authentication and the internet connection is lost (the device enters airplane mode), the app initially accepted the login attempt without providing feedback. The operation silently failed, with no visual indicators (such as loading spinners) or user-facing error messages. As a result, users remained on the login page with no indication of whether their request was processed, failed, or queued.

<img width="549" alt="Captura de pantalla 2025-04-23 a la(s) 7 35 41 a m" src="https://github.com/user-attachments/assets/bab976ec-f8c3-4936-b302-869cf4357374" />

**System Response (Before Improvements)**

* The app did not notify users of connectivity failure. The interface remained static, appearing unresponsive or broken.

<img width="379" alt="image" src="https://github.com/user-attachments/assets/8911c407-719f-49ed-9264-e68d2186e15e"/>

**Data Involved**

* Stored Data Type: User credentials (email/password) entered in form fields.

* Storage Location: No local storage was used to persist this action or provide recovery.

**Caching and Retry Strategy:** None, The login operation was not deferred or cached. No attempt to resume was made.

**Antipattern: Message with Exception Trace (MET)**

This antipattern occurs when technical error messages intended for debugging (such as Firebase or HTTP exception traces) are shown directly to end users. These messages contain internal exception names, bracketed codes, or raw error formats that confuse non-technical users.

The previous implementation violated good UX practices by exposing raw exception messages from FirebaseAuth, such as [firebase_auth/network-request-failed]..., directly to the user. This represents the “Message with Exception Trace (MET)” antipattern. These messages are technical, confusing, and provide no actionable guidance. 

**APP**

<img src="https://github.com/user-attachments/assets/1a79558c-bcd6-4337-9fb3-bcc7832b8551" width="200"/>

**Improved System Behavior Strategy**

* The system now checks for network availability via connectivity_plus, Authentication attempts are wrapped in a try-catch block to trap exceptions like network-request-failed, A loading indicator (CircularProgressIndicator) is used during the network operation to provide visual feedback.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/faba5d15-8b33-40b1-9a74-80a6d5f65f3f" />

* A modal AlertDialog is displayed to the user, explaining the connectivity issue clearly, and catch errors gracefully and show a user-friendly message instead of raw Firebase exception traces.

<img src="https://github.com/user-attachments/assets/a74b4bb3-427e-45dc-8f67-fea0a598b140" width="200"/>


**APP RESULTS - OFFLINE**

<img src="https://github.com/user-attachments/assets/af9ffcce-98c8-4457-a714-f5c16e44f513" width="200"/>

<img src="https://github.com/user-attachments/assets/c98f3618-a282-437d-8317-b6262940c75d" width="200"/>



### **POOF:** Homepage & Product List, No Offline Fallback When Fetching Products

In the _loadProducts() method (used in HomePage and ProductList), the app fetches all products from Firestore every time the screen is rendered. However, it doesn’t implement any kind of fallback or recovery in case the device is offline or loses connection, there’s no error message or user feedback indicating that connectivity is the issue.

<img width="519" alt="Captura de pantalla 2025-04-23 a la(s) 7 41 09 a m" src="https://github.com/user-attachments/assets/1b6a32ee-dd8c-4cf1-b1f7-133daee8cc65" width="200"/>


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
https://github.com/users/Isarquis/projects/2


## Ethics Video
