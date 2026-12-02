# MR GAME SHOP — Firebase setup

The website uses Firebase project `mr-game-shop-246b9`, Cloud Firestore, Firebase Authentication (Email/Password), and Firebase Storage.

## Required one-time Firebase actions
1. Firebase Console → Authentication → Sign-in method → enable Email/Password.
2. Authentication → Users → create/use your admin account. Copy that user's UID.
3. Replace `REPLACE_WITH_ADMIN_UID` in both `firestore.rules` and `storage.rules` with that exact UID.
4. Publish `firestore.rules` in Firestore Database → Rules.
5. Publish `storage.rules` in Storage → Rules. Ensure Firebase Storage is initialized for this project.
6. GitHub Pages serves `index.html` and `admin.html` from the main branch.

## Gallery image upload
In Admin → Products, choose **Choose from Gallery**. The selected image is uploaded to Firebase Storage at `products/`; the download URL is saved with the product document. No manually typed image URL is needed.

## Old product cleanup
After the Admin login and rules above are active, open Admin → Products → **Delete ALL old products**. It deletes only documents in the Firestore `products` collection and associated Storage files when their `imagePath` is recorded. It does not delete Orders, Customers, Settings, Authentication users, or the Firebase project.

## Order workflow
Customers submit orders on the store website. New order documents are written to `orders`. Admin can review orders, update statuses, and open affiliate links stored with the products.

Note: placing a Daraz order is a manual action by the store operator; this site does not automatically place an order on Daraz. Verify product availability, current price, shipping and customer consent before purchasing.
