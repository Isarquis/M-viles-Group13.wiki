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
### 1. No location access for map feature (filtering and centering)
* **Event description:** The user opens the map feature, but their device location is turned off. 
* **System response:** The center map button does not work and all the items are displayed, instead of only the ones nearby.
* **Possible antipatterns:**
1. **Lost content (Lost functionality):** The user can press the center map button, but the functionality will not work.
2.  **Non-existent Result Notification (Nonexistent notification of problem when performing an action):** The user is not notified of what is happening and that the device's location is off. 
* **Caching and retrieving strategy:** Save the last known location of the user to center the map and filtering the items. Also, ask the user to turn off the device's location to show the updated produts around him. 
* **Storage type:** Local (Caché) - last known location, Remote (Firebase) - 
* **Stored data type:** Latitude-longitude in doubles
![Untitled_2025-04-04_22-25-08](https://github.com/user-attachments/assets/77854daf-8718-49f9-80f4-a948ff8134b2)
