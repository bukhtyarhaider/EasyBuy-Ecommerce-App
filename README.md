<div align="center">

# EasyBuy

**Open-source React Native eCommerce application with customer shopping flows and admin product management.**

[![React Native](https://img.shields.io/badge/React_Native-Mobile_App-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![Android build](https://img.shields.io/badge/Download-Android_APK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/bukhtyarhaider/EasyBuy-Ecommerce-App/releases/download/app/EasyBuy-V1_9.apk)
[![GitHub stars](https://img.shields.io/github/stars/bukhtyarhaider/EasyBuy-Ecommerce-App?style=for-the-badge&logo=github)](https://github.com/bukhtyarhaider/EasyBuy-Ecommerce-App/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/bukhtyarhaider/EasyBuy-Ecommerce-App?style=for-the-badge&logo=github)](https://github.com/bukhtyarhaider/EasyBuy-Ecommerce-App/forks)

</div>

<img align="right" alt="EasyBuy React Native eCommerce app preview" src="image/easybuy_preview.png" height="220" />

EasyBuy is a cross-platform mobile commerce project that demonstrates a complete customer journey—from authentication and product discovery to cart and checkout—alongside an admin experience for managing catalog data.

The repository is useful as a learning reference, portfolio project, or starting point for developers exploring React Native eCommerce architecture.

## Features

### Customer experience

- Splash and onboarding flow
- Login, registration, and password recovery
- User profile and account management
- Product browsing and product details
- Shopping cart
- Checkout flow

### Admin experience

- Separate admin authentication
- Admin dashboard
- Add products
- View catalog inventory
- Edit product information

## Technology

- React Native
- JavaScript
- React Navigation
- Node.js backend integration
- Android application build

Companion backend: [abidrazaa/backend-node](https://github.com/abidrazaa/backend-node)

## Run locally

### Prerequisites

- Node.js and npm
- A React Native-compatible development environment
- Android Studio/emulator or a physical Android device

### Setup

```bash
git clone https://github.com/bukhtyarhaider/EasyBuy-Ecommerce-App.git
cd EasyBuy-Ecommerce-App
npm install
npm start
```

If the Metro cache becomes stale:

```bash
npm start -- --reset-cache
```

Follow the React Native CLI instructions printed in the terminal to launch the app on an emulator or device.

## Demo resources

- [Authentication and sign-up flow](https://drive.google.com/drive/folders/1jnFENm2_fdwvpfrqEZxrqx9pOThvSMa3)
- [Application demonstration](https://drive.google.com/drive/folders/1PNyGSzUDNxUtrmtVk9bp8Lp82INrSct-)
- [Android APK release](https://github.com/bukhtyarhaider/EasyBuy-Ecommerce-App/releases/download/app/EasyBuy-V1_9.apk)

## Project status

EasyBuy is an educational open-source project and reference implementation. Before production use, review authentication, API configuration, payment handling, secrets, dependency versions, error states, accessibility, and automated tests.

## Contributing

Contributions are welcome for documentation, bug fixes, dependency upgrades, tests, accessibility, and improvements to customer or admin workflows.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and test your change.
4. Open a pull request explaining the user impact.

---

Maintained by [Bukhtyar Haider](https://github.com/bukhtyarhaider) · Explore more [open-source projects](https://github.com/bukhtyarhaider?tab=repositories)
