# App Value Proposition 

# Micro-Optimization and Profiling
## Flutter - iOS - David Zamora, Natalia Ricaurte, Nicolas Riveros

## Kotlin - Android

# Feature and Design Details Overall by Sprint
## Flutter - iOS - David Zamora, Natalia Ricaurte, Nicolas Riveros

## Kotlin - Android


# Business Questions by Sprint

### Product detail, transactions - David Zamora

| Business Question | Type | Rationale | Sprint |
|-------------------|------|-----------|-----------|
| Which marketplace features (filters, entrepreneurship, messaging) are used the most and the least?| 3 | From this screen, we can track how often users interact with "Rent", "Buy Now", or "Place a Bid" options.|2|
| What is the most popular price range for different academic materials? | 4 | Understanding popular price ranges allows distributors or sellers to price items competitively and design better promotions. |3|


### PostProduct - Nicolas Riveros Velandia

Business questions to implement

| Business Question | Type | Rationale |Sprint |
|-------------------|------|-----------|-----------|
| Which marketplace features (filters, entrepreneurship, messaging) are used the most and the least? | 3 | Posting a product is one of the core features. Measuring its usage frequency helps determine whether it needs UX improvements or better visibility. |2|
| Given the data recompiled from the marketplace, which materials/type of materials are being sold the most? | 4 | Posting a product includes selecting a category and type. Analyzing this data reveals trends in what users post, helping inform marketing strategies and partnerships. |3|

### Homepage / ProductList - Natalia Ricaurte

| Business Question | Type | Rationale |Sprint |
|-------------------|------|-----------|-----------|
| How does the app handle multiple users searching for the same material simultaneously?  | 1 | Evaluates system scalability when users use search and filter features in the ProductList screen.     |2|
| How easy was it for you to find the product you were looking for? Did it take more than 5 seconds?          | 2 | Measures efficiency of search/filtering mechanisms inside the ProductList screen to identify UX improvements.     |3|
| What is the ratio of views/transactions for each feature?        | 3 | Helps detect features with high traffic but low conversions, signaling possible UX or trust issues.     |4|

### Authentication - Pablo Peñaranda

| Business Question | Type | Rationale |Sprint |
|-------------------|------|-----------|-----------|
|  How does the system handle 100+ concurrent login attempts while maintaining sub-second response times? | 1 | Tests whether coroutine threading and Firebase Auth can sustain performance during traffic spikes without degrading local SharedPreferences caching efficiency.|2|
| What percentage of users abandon the registration flow when encountering >2 form validation errors? | 2 | FMeasures UX friction caused by validation design, identifying if error messaging or validation sequencing drives user dropouts.|3|

### ListingProducts - Isabella Sarquis Buitrago

Business questions to implement

| Business Question | Type | Rationale |Sprint |
|-------------------|------|-----------|-----------|
| Where do users spend the most time within the app, and how can we optimize these sections for better engagement?| 5 | With the analytics pipeline and the implementation of the session class, the time spent in each feature can be timed. |2|
| Which listing attributes (images, descriptions, seller rating) impact purchase decisions the most? | 5 | When listing a product, clicks can be measured in each feature of the product, making possible to understand what attibute is more valuable for the buyer.|3|


#  Strategies

## Natalia Ricaurte

<details> <summary><strong>Eventual Connectivity Strategy (ECn)</strong></summary> <br>

Feature/View | Strategy | Technologies | Antipattern Fixed
-- | -- | -- | --
Login| Before attempting login, the app checks for internet using connectivity_plus. If offline, it blocks the request, shows a CircularProgressIndicator during processing, and then presents a clean AlertDialog explaining the issue. Technical exception traces are caught and hidden from the user. | connectivity_plus, try-catch, AlertDialog,<br>CircularProgressIndicator | MET (Message with Exception Trace)
ProductList | The app checks connectivity before querying Firestore. If offline, it skips the network call and loads product data from local Hive storage (offline_products). A red banner ("You are offline. Showing stored products.") is displayed. | connectivity_plus, Hive, offline banner UI | NIM (Non-Informative Message), SPN (Stuck Progress Notification)
Homepage (Recently Added) | The _loadProducts() method now stores Firestore data in Hive. On launch, the app checks for connectivity: if offline, it loads from cache using _loadCachedProducts() and sets _isOffline = true, triggering a user-visible warning. | Hive, connectivity_plus, conditional UI rendering | NNPPA (No Notification for Failed Action)
Image Loading | Product images are cached automatically by cached_network_image, allowing them to be shown offline if previously viewed. This improves visual continuity even with limited connectivity. | cached_network_image | NIM (Visual delay due to uncached image)
</details>

<details> <summary><strong>Local Storage Strategy</strong></summary> <br>

Feature/View | Strategy | Technologies | Stored Data
-- | -- | -- | ---|
LoginPage – Remember Me | Stores the last email entered using SharedPreferences when the "Remember Me" checkbox is selected. Prefills email field on next login. | SharedPreferences(Key/Value store) | Email string (saved_email)
Homepage – Product Caching | On successful Firestore fetch, product objects are stored in the Hivebox offline_products. On offline access, _loadCachedProducts()reads this local data. | Hive (NoSQL local DB) | Product list (as JSON maps)
SearchBar – Search History | Saves each search term with a timestamp in a local SQLite database, enabling search suggestions and trend analysis. | SQLite via sqflite | Search terms with timestamps
SearchBar – Backup File | As a backup, each search term is also appended to a local .txt file using Dart's FileSystem API, ensuring redundancy. | dart:io (plain text file) | List of search terms (one per line)
</details>


<details> <summary><strong>Caching Strategy</strong></summary> <br>

Feature | Strategy | Technologies | Policy
-- | -- | -- | ------|
Product Images | Images loaded via network are automatically stored in memory and on disk for future reuse. Memory cache is faster but volatile; disk cache persists between sessions. | cached_network_image | Memory + disk cache with LRU eviction
Homepage – Product List | Products are cached in Hive after successful Firestore fetch. These are retrieved during offline access, enabling full app navigation without internet. | Hive | Manual overwrite per fetch
Homepage – Recommended Products | Uses a custom LRUCache implementation (via LinkedHashMap) to store up to 5 most relevant products based on search history. | In-memory LRUCache | Auto-evicts oldest item (LRU) when full
</details>

<details> <summary><strong>Multithreading / Concurrency Strategy</strong></summary> <br>
<head></head>
Feature / View | Strategy Type | Description | Technology Used | Benefit
-- | -- | -- | -- | --
SearchBar | Future + async/await | Handles I/O-bound operations (fetching products, saving search terms, writing backups). | FirestoreService, SQLite, File, Future | Keeps UI responsive during data-heavy tasks.
LoginPage | Future with Handler (.then()/ .catchError() )| Loads and stores user email using SharedPreferences with success/error flow control. | SharedPreferences, Future | Handles async logic cleanly for small, quick tasks.
HomePage | Connectivity Listener with StreamSubscription | Monitors online/offline state and triggers fallback data loading or Firestore fetch. | connectivity_plus, StreamSubscription | Enables real-time response to network changes.
HomePage (LRU) | Async Recommendation Filtering | Filters _allProducts using top search terms and updates LRU in memory cache. | Future, custom LRUCache | Speeds up access to relevant items; avoids recomputation.
_loadCachedProducts() | Async Hive Read | Reads cached product list from Hive when offline. | Hive, Future | Enables full offline product navigation without blocking UI.


</details>

## David Zamora

<details> <summary><strong>Eventual Connectivity Strategy (ECn)</strong></summary> <br>

</details>

<details> <summary><strong>Local Storage Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Caching Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Multithreading / Concurrency Strategy</strong></summary> <br>

</details>


## Nicolas Riveros

<details> <summary><strong>Eventual Connectivity Strategy (ECn)</strong></summary> <br>
</details>

<details> <summary><strong>Local Storage Strategy</strong></summary> <br>
</details>

<details> <summary><strong>Caching Strategy</strong></summary> <br>
</details>

<details> <summary><strong>Multithreading / Concurrency Strategy</strong></summary> <br>
</details>


## Isabella Sarquis 

<details> <summary><strong>Eventual Connectivity Strategy (ECn)</strong></summary> <br>

</details>

<details> <summary><strong>Local Storage Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Caching Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Multithreading / Concurrency Strategy</strong></summary> <br>

</details>


## Pablo R Santiago Peñaranda

<details> <summary><strong>Eventual Connectivity Strategy (ECn)</strong></summary> <br>

</details>

<details> <summary><strong>Local Storage Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Caching Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Multithreading / Concurrency Strategy</strong></summary> <br>

</details>



## Pablo Méndez 

<details> <summary><strong>Eventual Connectivity Strategy (ECn)</strong></summary> <br>

</details>

<details> <summary><strong>Local Storage Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Caching Strategy</strong></summary> <br>

</details>

<details> <summary><strong>Multithreading / Concurrency Strategy</strong></summary> <br>

</details>


# Kotlin APK

# Milestone and issues
https://github.com/Isarquis/M-viles-Group13/milestones

# Kanban Board

# Ethics Video