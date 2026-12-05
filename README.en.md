# RESTAPP

[Русский](README.md) · **English**

An iOS food-ordering client. Users can choose a restaurant, browse its menu, fill a cart, and revisit completed orders from their profile.

Second-year course project.

## Ordering flow

1. Sign in or create an account.
2. Choose a restaurant and browse its menu by category.
3. Open an item and add the desired quantity to the cart.
4. Confirm the order and find it in your order history.

The payment screen completes the coursework flow by writing the order to Firestore.

## Project architecture

- The [scenes](RESTAPP/Scenes) are built with UIKit. Each module splits interaction logic, view data preparation, and navigation between an Interactor, a Presenter, and a Router.
- The [services](RESTAPP/Services) load the catalog from Firestore, manage the cart, and create orders. Firebase Authentication handles registration and sign-in.
- The Firebase SDK and SDWebImage are integrated with Swift Package Manager.

## Open in Xcode

1. Open [RESTAPP.xcodeproj](RESTAPP.xcodeproj) and let Xcode resolve the dependencies. The minimum deployment target is iOS 16.0.
2. For the demo, create your own test Firebase project and register an iOS app with bundle ID `HSE.RESTAPP`. Replace `RESTAPP/GoogleService-Info.plist` with the test project's configuration and enable email and password sign-in.
3. Create test documents in Firestore. The app reads the catalog from `restaurants/{restaurantId}/categories/{categoryId}/meals/{mealId}`. See the [catalog service](RESTAPP/Services/FirebaseService.swift) for the field names and the [order service](RESTAPP/Services/OrderService.swift) for order placement. Order access follows the rules of the test Firebase project.
4. Run the **RESTAPP** scheme in iPhone Simulator. Check that the test account can see the menu and that a new order appears in its history.

## Firestore access rules

The [Firestore rules](firestore.rules) allow signed-in users to browse the catalog and restrict order operations to their owners. Seed the catalog through the Firebase Console or Admin SDK. Use a local demo project to verify the rules with Firestore Emulator. Calculate order totals on the server for real payments.

```bash
firebase emulators:start --only firestore --project demo-restapp
```
