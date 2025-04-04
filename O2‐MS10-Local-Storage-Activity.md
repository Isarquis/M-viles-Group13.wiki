# Storage Strategies

| What is saved?                 | Why is it saved? | Where is it saved? |
|--------------------------------|------------------|---------------------|
| **User Credentials**          | Sensitive data required for authentication and security. | **Hybrid**. Local: app-specific files. Remote: secure storage server. |
| **Transaction Information**   | Required to keep track of purchases, bids, or rentals made by the user. | **Hybrid**. Local: SQL DB. Remote: SQL DB. |
| **User Personalized Profile Photo** | Only relevant to the user. The user can configure it, and the path will be saved for future use. | **Local**: shared preferences. |
| **Product Information**       | Necessary to display product details to users for buying, renting, or bidding. | **Hybrid**. Local: SQL DB. Remote: SQL DB. |
| **Location of the User**      | Used to show nearby products and services relevant to the user. | **Local**: cached. |
| **Product Photos**            | Displayed when required, fetched once, and available until the app is closed. | **Local**: cached. |
| **Bid Information**           | Necessary to track bidding progress and update users accordingly. | **Hybrid**. Local: SQL DB. Remote: SQL DB. |

# Eventual Connectivity Scenarios
### 1. 
* Title/ID
* Event description
* System response
* Possible antipatterns
* Caching and retrieving strategy
* Storage type
* Stored data type