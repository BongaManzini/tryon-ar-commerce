# TryOn AR Commerce

**Discipline:** Software Engineering

A Flutter virtual try-on and retail commerce app that combines on-device selfie segmentation, a 2D garment overlay canvas, ARCore/ARKit placement, and a Three.js 360° viewer. It lets shoppers preview clothing on their own silhouette or in physical space before checking out through an affiliate-tracked storefront link.

Live demo: https://bongamanzini.github.io/tryon-ar-commerce/

## What it does

- **On-device selfie segmentation**: Uses `google_mlkit_selfie_segmentation` to separate a person's silhouette from the background and convert the confidence buffer into a smoothed RGBA alpha mask, with a procedural fallback silhouette for testing without a camera.
- **2D try-on canvas**: Uses Flutter's `InteractiveViewer` and `Matrix4` transforms so you can drag, pinch-scale, and rotate garments over a cutout, toggle layer order, and adjust opacity.
- **3D 360° studio**: Extracts textures from photos of physical garments and renders them on a 3D mannequin inside a Three.js WebGL viewport (`webview_flutter`) with orbital rotation, angle presets (0°, 90°, 180°, 270°), and optional camera passthrough.
- **AR live view**: Detects horizontal and vertical planes using `ar_flutter_plugin` (ARCore on Android, ARKit on iOS) to anchor garments in physical space, with a simulated AR mode for devices and simulators without AR support.
- **In-store barcode scanning & storefront checkout**: Reads EAN-13, UPC, Code 128, and QR tags via `google_mlkit_barcode_scanning` to load matching items from the catalog, connects to a Shopify Storefront GraphQL client, and appends affiliate attribution parameters (`ref`, `subid`, `click_id`, `source`) before opening checkout via `url_launcher`.
- **Saved looks & deep links**: Persists wishlist items locally with Hive and handles `tryon://` and `https://fitpreview.com` app links.

## Stack

- **Framework & state**: Dart, Flutter (`>=3.10.0`), `flutter_riverpod`, `go_router`
- **Vision & AR**: `google_mlkit_selfie_segmentation`, `google_mlkit_barcode_scanning`, `ar_flutter_plugin`, `camera`, `image_picker`, `image`
- **3D & rendering**: Three.js via `webview_flutter`, `vector_math`
- **Storage & networking**: `hive`, `hive_flutter`, `dio`, `app_links`, `url_launcher`

## Platform notes

- **Android** (`android/`): Targets SDK 34 with `minSdkVersion 24` (required by ML Kit and ARCore). ARCore is marked optional in `AndroidManifest.xml` so devices without AR hardware can still run the 2D try-on and catalog features.
- **iOS** (`ios/`): Configured for iOS 14.0+ in `ios/Podfile` with camera and photo library usage descriptions plus the `tryon://` URL scheme in `Info.plist`.

## Running locally

Requires the [Flutter SDK](https://docs.flutter.dev/get-started/install) (`>=3.10.0`, Dart `>=3.0.0`). On macOS for iOS builds, CocoaPods is also required.

```bash
# Install dependencies
flutter pub get

# Run on a connected device or use the helper script
./run.sh            # Auto-detect device
./run.sh android    # Run on Android
./run.sh ios        # Run pod install and launch on iOS
./run.sh web        # Run in Chrome
```

To run the unit tests (covering matrix math, affiliate query parameters, and model serialization):

```bash
flutter test
# or: ./run.sh test
```

Release builds:

```bash
flutter build apk --release
flutter build ipa
```
