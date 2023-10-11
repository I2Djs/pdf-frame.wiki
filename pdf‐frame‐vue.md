PDF-Frame component for Vuejs Framework. It implements vuejs custom renderer, thereby leveraging template engine and reactivity capabilities.

## Installation

``` Javascript
npm install @i2d/pdf-frame-vue
```

## Integration

Register the pdf-frame-componenet to you application as shown below.
Add the following code in vue entry file : main.js 
``` Javascript
import pdfFrame from "@i2d/pdf-frame-vue";
createApp(App).component("pdfFrame", pdfFrame)
```