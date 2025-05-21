# App Value Proposition 

# Micro-Optimization and Profiling
## Flutter - iOS - David Zamora, Natalia Ricaurte, Nicolas Riveros

## Kotlin - Android

# Feature and Design Details Overall by Sprint
## Flutter - iOS - David Zamora, Natalia Ricaurte, Nicolas Riveros

## Kotlin - Android


# Business Questions by Sprint

# Business questions (BQ)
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

## Flutter - iOS - David Zamora, Natalia Ricaurte, Nicolas Riveros

### Eventual Connectivity Strategy (ECn)

### Local Storage Strategy

### Caching Strategy

### Multithreading / Concurrency Strategy

## Kotlin - Android

### Eventual Connectivity Strategy (ECn)

### Local Storage Strategy

### Caching Strategy

### Multithreading / Concurrency Strategy

# Kotlin APK

# Milestone and issues
https://github.com/Isarquis/M-viles-Group13/milestones

# Kanban Board

# Ethics Video