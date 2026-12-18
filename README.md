# TechHub – Multi-Vendor Tech E-Commerce Platform

**A multi-role Android marketplace for technology products, combining e-commerce functionality with specialized tools for PC building and smartphone discovery.**

TechHub is designed to bring customers, technology vendors, and administrators together through a centralized marketplace. Beyond conventional product browsing and purchasing, the platform aims to provide tools that help users evaluate hardware compatibility and discover smartphones based on their specifications.

## Project Status

Under active development.

### Implemented Features

- Android application navigation and initial screen structure.
- Firebase Authentication integration.
- Cloud Firestore integration.
- Role-based login and access workflows.
- Administrator panel for reviewing and approving accounts.
- Fallback administrator account for initial administrative access.

### Planned Features

#### Marketplace and Product Management
- Vendor product uploads and listing management.
- Product categories and filtering.
- User profiles with viewing and editing capabilities.
- Shopping cart, checkout, and order tracking.

#### PC Builder
- Interactive PC component selection.
- Component compatibility validation.
- Hardware bottleneck analysis.
- Guidance for assembling compatible PC configurations.

#### Phone Finder
- GSMArena-style smartphone discovery and search.
- Specification-based filtering and comparison.
- Smartphone recommendations based on user-selected requirements.

#### Communication and Notifications
- Email notifications for account approvals.
- Real-time communication between customers and vendors.
- Push notifications through Firebase Cloud Messaging.

## User Roles

| Role | Responsibilities |
|---|---|
| Customer | Browse products, discover devices, and place orders. |
| Vendor | Manage product listings and fulfill customer orders. |
| Administrator | Approve users and vendors and oversee platform operations. |

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Kotlin |
| Platform | Android |
| UI | Android XML |
| Architecture | MVVM |
| ViewModel and State Observation | Android ViewModel, LiveData |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| Storage | Firebase Storage (planned) |
| Navigation | Android Navigation Component |
| Push Notifications | Firebase Cloud Messaging (planned) |

## Architecture

TechHub follows the Model-View-ViewModel (MVVM) architectural pattern.

- **View:** Android XML layouts and application screens.
- **ViewModel:** Handles UI-related state and application logic.
- **Model:** Represents application data and backend interactions.
- **Firebase:** Provides authentication and cloud database services.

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
   - Enable Firebase Authentication and Cloud Firestore.

4. Sync the Gradle project and allow dependencies to resolve.

5. Build and run the application on an emulator or physical Android device.

## Future Development

The roadmap focuses on completing the marketplace workflows, expanding product discovery capabilities, and implementing the PC Builder and Phone Finder modules.
