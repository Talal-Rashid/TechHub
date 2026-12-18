# TechHub – Multi-Vendor Tech E-Commerce Platform

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVVM-6A5ACD?style=for-the-badge)
![Backend](https://img.shields.io/badge/Backend-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Services](https://img.shields.io/badge/Services-FCM-FF6F00?style=for-the-badge&logo=firebase&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

**A multi-role Android marketplace for technology products, featuring comprehensive e-commerce workflows, intelligent PC building, and specification-based smartphone discovery.**

TechHub is an Android e-commerce platform connecting customers, technology vendors, and administrators through a centralized marketplace. Beyond conventional online shopping, it integrates specialized tools for PC component compatibility analysis, hardware bottleneck evaluation, and smartphone discovery.

## Key Features

### 1. Multi-Vendor Marketplace

- Browse technology products across multiple categories.
- Explore products using category-based filtering.
- Vendor product listings and inventory management.
- Product uploads and listing management.
- Shopping cart, checkout, and order processing.
- Order tracking and status updates.

### 2. PC Builder

An interactive PC configuration tool designed to help users assemble compatible computer systems.

- Select and configure PC components.
- Validate component compatibility.
- Analyze potential hardware bottlenecks.
- Evaluate configurations before purchasing components.

### 3. Phone Finder

A smartphone discovery tool inspired by GSMArena's specification-based search experience.

- Search and explore smartphone specifications.
- Filter devices using technical specifications.
- Compare available devices.
- Discover phones based on user requirements.

### 4. User Management and Role-Based Access

TechHub supports three distinct user roles:

| Role | Capabilities |
|---|---|
| Customer | Browse products, use discovery tools, place orders, and communicate with vendors. |
| Vendor | Manage product listings, handle orders, and communicate with customers. |
| Administrator | Approve users and vendors, manage platform data, and oversee marketplace operations. |

Additional account functionality includes:
- Firebase authentication.
- Administrator-controlled account approval.
- User profile viewing and updating.
- Email notifications for account approvals.

### 5. Order Management and Communication

- Shopping cart and checkout workflows.
- Order processing and tracking.
- Real-time chat between customers and vendors.
- Push notifications for relevant application events.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Kotlin |
| Platform | Android |
| UI | Android XML |
| Architecture | MVVM |
| UI State Management | ViewModel, LiveData |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File Storage | Firebase Storage |
| Navigation | Android Navigation Component |
| Push Notifications | Firebase Cloud Messaging |

## Architecture

TechHub follows the Model-View-ViewModel (MVVM) architectural pattern.

- **View:** Android XML layouts and application screens.
- **ViewModel:** Manages UI-related state and application logic.
- **Model:** Handles application data and backend interactions.
- **Firebase:** Provides authentication, cloud database, and file storage services.

## Getting Started

### Prerequisites
- Android Studio
- Android SDK
- JDK compatible with the project's Gradle configuration
- Firebase project

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Talal-Rashid/TechHub.git
   ```

2. Open the project in Android Studio.

3. Configure Firebase:
   - Create a Firebase project.
   - Register the Android application using its package name.
   - Download `google-services.json`.
   - Place it in the appropriate app module directory.
   - Enable Firebase Authentication, Cloud Firestore, and Firebase Storage.

4. Configure Firebase Cloud Messaging and any required notification settings.

5. Sync the Gradle project and resolve dependencies.

6. Build and run the application on an emulator or compatible Android device.

## Project Status

Completed multi-vendor Android e-commerce application featuring role-based marketplace workflows, PC component configuration, and smartphone discovery.
