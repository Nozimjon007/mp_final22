# Coffee Shop App

A modern, feature-rich coffee shop application built with Flutter and Firebase.

## Features

### User Features
- **Authentication**: Sign up, login, and profile management.
- **Product Browsing**: View coffee products by category.
- **Product Details**: View product details, select sizes, and add to favorites.
- **Cart & Checkout**: Manage cart items, select sizes, and place orders with delivery address selection.
- **Order History**: View past orders and their status.
- **Profile Management**: Update name, email, and phone number.

### Admin Features
- **Dashboard**: Overview of products, orders, and users.
- **Product Management**: Add, edit, and delete products (with size options and category dropdown).
- **Order Management**: View all orders and manage live orders (accept/decline).
- **User Tracking**: View registered users.

## Tech Stack

- **Frontend**: Flutter (Dart)
- **Backend**: Firebase (Authentication, Firestore)
- **State Management**: Provider

## Setup Instructions

1.  **Prerequisites**:
    *   Flutter SDK installed.
    *   Firebase project set up.

2.  **Installation**:
    ```bash
    git clone <repository-url>
    cd coffee_shop_app
    flutter pub get
    ```

3.  **Firebase Configuration**:
    *   Ensure `firebase_options.dart` is configured for your project.
    *   Enable **Authentication** (Email/Password).
    *   Enable **Firestore Database**.

4.  **Run the App**:
    ```bash
    flutter run
    ```

## Admin Access

To access the admin dashboard, sign up or login with the email: `admin@mail.com`.
