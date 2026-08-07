

# wx-exif

A lightweight, dependency-free `uni-app` utility for extracting EXIF and IPTC metadata from images. Optimized for WeChat Mini Programs but fully compatible with other uni-app target platforms.

## 📖 Description
`wx-exif` provides robust client-side image metadata parsing without requiring server-side processing. It supports extracting camera settings, timestamps, GPS coordinates, copyright info, and more directly within uni-app environments. The project includes a ready-to-use example page and two parsing implementations (async & sync) to suit different architectural needs.

## ✨ Features
- 🔍 Extract full EXIF metadata (date/time, camera model, exposure, ISO, flash, etc.)
- 📄 Parse IPTC metadata (captions, credits, keywords, copyright, byline)
- 📍 Convert GPS tags to decimal latitude/longitude coordinates
- 🌐 Supports Data URIs, Blob URLs, Network URLs, and local file paths
- 📦 Zero dependencies, pure JavaScript implementation
- 📱 Optimized for WeChat Mini Program (`mp-weixin`), works across all uni-app platforms

## 📦 Installation

### 1. Use as a Library
Copy `js_sdk/izExif/izExif.js` into your uni-app project's `js_sdk/` directory.

### 2. Run the Demo
Clone the repository and open it with **HBuilderX**. The project is a complete uni-app application demonstrating image selection and EXIF extraction.

## 🚀 Usage

### Basic Example (Async)
The recommended approach uses the exported async functions from `izExif.js`.

```javascript
import { getImageData, getFloatLocationByExif } from '@/js_sdk/izExif/izExif.js';

// 1. Select image (uni-app)
uni.chooseImage({
  count: 1,
  sizeType: ['original'],
  success: (res) => {
    const src = res.tempFilePaths[0];
    
    // 2. Parse EXIF
    getImageData(src).then(({ exif, iptc }) => {
      console.log('EXIF:', exif);
      console.log('IPTC:', iptc);
      
      // 3. Get GPS coordinates
      const location = getFloatLocationByExif(exif);
      if (location) {
        console.log(`Latitude: ${location.lat}, Longitude: ${location.lon}`);
      }
    }).catch(err => console.error(err));
  }
});
```

### Synchronous Alternative
For scenarios requiring immediate parsing (e.g., processing `ArrayBuffer` directly), use the module in `pages/index/myexif.js`:
```javascript
import myexif from '@/pages/index/myexif.js';

const arrayBuffer = await uni.getFileSystemManager().readFileSync(src);
const result = myexif.handleBinaryFile(arrayBuffer);
console.log(result.data);
```

## 📡 API Reference

| Method | Description | Parameters | Returns |
|--------|-------------|------------|---------|
| `getImageData(img)` | Asynchronously parses EXIF & IPTC data from an image | `img` (String): Path, Data URI, or Blob URL | `Promise<{ exif: Object, iptc: Object }>` |
| `getFloatLocationByExif(exif)` | Converts GPS tags to decimal coordinates | `exif` (Object): EXIF data object | `Object { lat, lon }` or `null` |
| `handleBinaryFile(binFile)` | Synchronous parser for `ArrayBuffer` | `binFile` (ArrayBuffer): Raw image bytes | `Object { data, iptcdata }` |

## 📂 Project Structure
```
wx-exif/
├── js_sdk/izExif/izExif.js    # Async EXIF/IPTC parser (recommended)
├── pages/index/myexif.js      # Synchronous EXIF parser alternative
├── pages/index/index.vue      # Demo page showing usage with uni.chooseImage
├── manifest.json              # uni-app manifest (supports mp-weixin, H5, App, etc.)
└── pages.json                 # Page routing configuration
```

## 🛠 Environment & Compatibility
- **Framework**: uni-app (Vue 2/3 compatible)
- **Primary Target**: WeChat Mini Program
- **Supported Platforms**: `mp-weixin`, `mp-alipay`, `mp-baidu`, `mp-toutiao`, `H5`, `App`
- **Dependencies**: None

## 📜 License
MIT
