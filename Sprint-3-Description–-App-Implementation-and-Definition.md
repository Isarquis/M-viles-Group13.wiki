# List of all the features

## Flutter - iOS
 
Natalia Ricaurte - Features

*  Product list:Display of all available products, Filtering by category and product type, Search functionality,Product details

* Authentication: Email/password-based login and registration with validation, Firebase Auth integration, Session persistence and logout|

* Home Page: Personalized product recommendations based on search history, Horizontally scrollable list showing latest product entries, Local search suggestions and filtering, Search terms stored for recommendations.

David Zamora - Features

Nicolas Riveros - Features


## Kotlin - Android


# Eventual connectivity strategies

## PPOFS

## David Zamora

We identified a performance point of failure in the widget where the product list is defined, specifically in the _loadProducts function. The app is requesting all products from the database, regardless of their availability status, and then filtering them in the client-side to keep only those marked as "available". This results in unnecessary data being transferred and processed, which can impact both network usage and memory consumption on the user’s device.

The issue arises because the Firestore query does not include any filtering criteria, so it retrieves all documents in the collection. This is inefficient, especially as the database grows over time, because it transfers a large volume of irrelevant data that must then be filtered in memory on the client side.
Filtering code:

![image](https://github.com/user-attachments/assets/e9368e2c-8790-4ae4-bba4-3dedd548c2a8)

Current DB access:

![image](https://github.com/user-attachments/assets/ec5e43e8-2667-4f50-ae65-c48cac6289cb)

To fix this performance issue, the query should be optimized to retrieve only products with "available" status directly from Firestore. This reduces both network usage and client-side processing, significantly improving performance.

![image](https://github.com/user-attachments/assets/cd45d289-1da3-48ff-a658-36a2ebf61513)



## Flutter - iOS

## Kotlin - Android

# Business questions (BQ)

# Eventual connectivity scenarios and behavior of the map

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
