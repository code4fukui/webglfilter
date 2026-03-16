# webglfilter
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

This project provides a set of WebGL-based filters that can be applied to images and video streams. The filters include grayscale, mono, mosaic, and various convolution-based filters like box blur, Gaussian blur, sharpen, and edge detection.

## Demo
You can see a demo of the filters in action on the project's GitHub pages: [https://code4fukui.github.io/webglfilter/](https://code4fukui.github.io/webglfilter/)

## Features
- Grayscale filter
- Mono filter 
- Mosaic filter
- Convolution-based filters:
  - Box Blur
  - Gaussian Blur
  - Sharpen
  - Unsharpen
  - Edge Detection
  - Emboss
- Supports applying filters to video streams

## Requirements
This project requires a modern web browser that supports WebGL.

## Usage
To use the filters, you can import the relevant functions and shader sources from the corresponding JavaScript files. For example, to use the grayscale filter:

```javascript
import { init, filterImage } from './filter.js';
import { getVertexShaderSource, getFragmentShaderSource } from './grayscale.js';

init(canvas, getVertexShaderSource(), getFragmentShaderSource());
filterImage(canvas, videoElement);
```

See the HTML files in the project for more usage examples.

## License
This project is licensed under the [MIT License](LICENSE).
