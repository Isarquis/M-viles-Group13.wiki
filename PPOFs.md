## David Zamora

We identified a performance point of failure in the widget where the product list is defined, specifically in the _loadProducts function. The app is requesting all products from the database, regardless of their availability status, and then filtering them in the client-side to keep only those marked as "available". This results in unnecessary data being transferred and processed, which can impact both network usage and memory consumption on the user’s device.

The issue arises because the Firestore query does not include any filtering criteria, so it retrieves all documents in the collection. This is inefficient, especially as the database grows over time, because it transfers a large volume of irrelevant data that must then be filtered in memory on the client side.
Filtering code:
![image](https://github.com/user-attachments/assets/e9368e2c-8790-4ae4-bba4-3dedd548c2a8)

Current DB access:
![image](https://github.com/user-attachments/assets/ec5e43e8-2667-4f50-ae65-c48cac6289cb)

To fix this performance issue, the query should be optimized to retrieve only products with "available" status directly from Firestore. This reduces both network usage and client-side processing, significantly improving performance.
![image](https://github.com/user-attachments/assets/cd45d289-1da3-48ff-a658-36a2ebf61513)


