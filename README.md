# AUTO CRAFT 3D Garage starter

This version adds a basic 3D viewer that can load local `.glb` / `.gltf` car models and supports drag-to-rotate and zoom using OrbitControls. It includes a simple demo car so the screen is not empty.

## Important limitations
- It does NOT turn a regular photo into a 3D model. That requires connecting an AI image-to-3D service, backend/API credentials, and handling its cost/privacy terms.
- The viewer loads Three.js modules from jsDelivr, so the device needs internet access. For an offline production app, bundle and review the Three.js files locally.
- A 3D car model file (GLB/GLTF) must be supplied to test a real car. A normal JPG/PNG photo is not a 3D model.
- This is a development starter, not a compiled APK. Open in Android Studio, sync Gradle, then Build > Build APK(s).
- No live vehicle speed, music integration, navigation, or default-launcher behavior is included yet.

## Build APK using GitHub Actions (no PC required after upload)
This project includes `.github/workflows/android-apk.yml`. Upload the project files to a GitHub repository, then open Actions and run **Build AUTO CRAFT APK**. Download the `AUTO-CRAFT-debug-APK` artifact from the completed run. This is a debug APK for testing, not a Play Store release.
