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
## 1. No location access for map feature (filtering and centering)

### **Event description** 
The user opens the map feature, but their device location is turned off. 

### **System response**
The center map button does not work and all the items are displayed, instead of only the ones nearby.

### **Possible antipatterns**

1. **Lost content (Lost functionality):** The user can press the center map button, but the functionality will not work.
2.  **Non-existent Result Notification (Nonexistent notification of problem when performing an action):** The user is not notified of what is happening and that the device's location is off. 

### **Caching and retrieving strategy** 
Save the last known location of the user to center the map and filtering the items. Also, ask the user to turn off the device's location to show the updated produts around him. 

### **Storage type:** 
Local (Caché) - last known location, Remote (Firebase)

### **Stored data type:** 
Latitude-longitude in doubles

### Eventual connectivity diagram
![Untitled_2025-04-04_22-25-08](https://github.com/user-attachments/assets/77854daf-8718-49f9-80f4-a948ff8134b2)

## 2. No Connectivity for Product List Search (Filtering and Display)

### **Event Description**

The user opens the product list and attempts to search or filter products, but there is no active internet connection or connectivity is unstable.

### **System Response** 
* If previously viewed products are cached, the system displays them.
* If no cache exists, the product list appears empty or partially loaded.
* Search functionality may be limited to locally stored data.

### **Possible Antipatterns**  
* Lost Content: The search bar is usable, but doesn't return results because there's no connection and no data locally.

* Non-existent Result Notification: The user isn’t informed that results may be incomplete due to lack of internet.

* Lost Content – Blank Image (BI): The app attempts to load product images from the network. When offline or under poor connectivity, the image containers remain blank, and the user is not notified that the image failed to load. This can lead to the impression that content is missing or the product does not exist.

### **Caching and Retrieving Strategy**  
* Local Storage (Cache): Store a snapshot of product data (name, price, ID, thumbnail) for offline access.
* Remote Storage (Firebase): Full product data including high-resolution images and real-time availability.

### **Stored Data Type**

* **Basic product info:** Strings for product names and categories; numbers for prices and product IDs.
* **Image data:** URLs (AWS-S3). 

### Eventual connectivity diagram
![Empathy map Template_2025-04-05_00-02-18](https://github.com/user-attachments/assets/fc680e54-94dc-46b8-afd5-bca684948134)

## 3. No connectivity to access user credentials

### **Event description** 
The user attempts to login but their device doesn't have an internec connection.

### **System response**
The app should try to verify the users login information but, upon a connection time-out, it needs to notify the user of the lack of connection.

### **Possible antipatterns**

1. **Non informative message:** The app notifies about the failure of a process but not that is the login nor the lack of connection.
2.  **Stuck progress notification:** The app gets stuck trying to retrieve the users credentials. 

### **Caching and retrieving strategy** 
Remote storage, notify of the unavailability and queue the query to the database.

### **Stored data type:** 
Strings with the username and password, properly encripted due to security concerns. 

### Eventual connectivity diagram
![EventualConectivityUserCredentials drawio](https://github.com/user-attachments/assets/4ce5ea1c-a966-433c-8332-28d66e7319e4)


## 4. No Connectivity for Profile Photo Update

### Event Description
The user attempts to update their profile photo while offline or with unstable connectivity.

### System Response

* The new photo is saved locally and marked as "pending upload."

* The UI immediately displays the updated photo from the local cache.

* A subtle banner informs the user that the photo will sync to their profile once connectivity resumes.

### Possible Antipatterns

* **Lost Content:** The app fails to save the photo locally, causing the change to disappear after app restart.

* **Non-existent Result Notification:** The user is unaware the photo hasn’t synced to the server, leading to confusion on other devices.

* **Misleading UI State:** The photo appears updated locally but remains unchanged for other users or devices.

### Caching and Retrieving Strategy

* **Local Storage (Shared Preferences):** Save the file path to the cached image and flag it for synchronization.

* **Remote Storage (Firebase):** Automatically upload the image file and update the profile photo URL once online.

* **Conflict Handling:** If the user updates the photo again before syncing, prioritize the most recent version.

### Stored Data Type

* **Local:** Image file (byte array or cached file path).

* **Remote:** Image URL (AWS-S3) linked to the user profile.

### Eventual Connectivity Diagram
![Connectivity diagram](https://github.com/ppenaranda/personal-attachment/blob/main/Connectivity%20Diagram_2025-04-05_00-40-06.png)


## 5. No Connectivity for Product Purchase


### Event Description
The user attempts to purchase a product, but their device has no active internet connection or the connection is unstable at the time of purchase.

### System Response

* The system saves the purchase request locally as a “pending purchase” and shows a confirmation screen stating that the transaction will be completed once connectivity is restored.

* The UI immediately displays the pending status and notifies the user that the purchase is in process and will sync to the server once back online.

### Possible Antipatterns

* **Lost Content:** The user does not see the pending purchase stored locally after attempting the transaction without connectivity.

* **Non-existent Result Notification:** The user is not informed about the inability to complete the purchase due to connectivity issues, leading to frustration when they try to complete the action again.

* **Misleading UI State:** The purchase appears successful in the UI but fails to reflect on the server once connectivity is restored, causing inconsistencies across devices.

### Caching and Retrieving Strategy

* **Local Storage (Cache):** Save a snapshot of the product details (product ID, price, user information) and the “pending” purchase status for offline access.

* **Remote Storage (Firebase):** Once connectivity is restored, sync the “pending” purchase request to the server, including the user and product data, and update the purchase status.

### Stored Data Type

* **Local Storage:** Product ID, user ID, product price, and purchase status (pending).

* **Remote Storage (Firebase):** Complete transaction data, including purchase confirmation, order number, payment status, and product inventory updates.

### Eventual Connectivity Diagram
<img width="949" alt="image" src="https://github.com/user-attachments/assets/395009bf-893a-4302-8230-09dc7ff3e617" />

## 6. No Connectivity for Bid Submission

### **Event Description**  
The user attempts to place a bid on a product, but their device has no active internet connection or the connection is unstable at the time of bidding.

### **System Response**  
* The system saves the bid request locally as a “pending bid.”  
* The UI displays a clear message indicating that the bid is pending and will be submitted once connectivity is restored.  
* The product is temporarily locked for re-bidding by the same user until confirmation or failure is received after reconnection.

### **Possible Antipatterns**  
* **Lost Content:** The bid is not saved locally and disappears after app restart.  
* **Non-existent Result Notification:** The user is not informed that the bid hasn’t been submitted.  
* **Misleading UI State:** The bid appears accepted, but no record exists in the backend.  
* **Bid Conflict:** The user places multiple offline bids, which all sync at once, causing logic errors.

### **Caching and Retrieving Strategy**  
* **Why is it saved?** To guarantee that the bid action is not lost when the user is offline, and to ensure it gets processed once connectivity is restored.  
* **Cache then network:** If there is no conection, it Saves the bid locally first and provide visual feedback that the bid is pending, not confirmed, until it is synced.  
* **Local Storage (SQL DB):** Save bid details (product ID, user ID, bid amount, status = "pending").  
* **Remote Storage (Firebase):** Sync pending bids once online, validate if the bid is still valid, and update the bid status accordingly.

### **Stored Data Type**  
* **Local:** productID (int), userID (int), bidAmount (float), status (string: "pending")  
* **Remote:** Full bid info + timestamp + server confirmation status

### Eventual Connectivity Diagram
<img width="730" alt="image" src="https://github.com/user-attachments/assets/d0f64b30-efd3-40e8-a6bc-c570890a0cd8" />
