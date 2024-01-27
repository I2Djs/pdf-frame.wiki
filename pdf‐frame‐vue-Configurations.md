# PDF-Frame-Vue Configuration

PDF-Frame-vue supports a wide range of configurations for both PDF and Canvas rendering.

## PDF Configurations

Below is an example of how to configure `pdfFrame` component:

```Javascript
<pdfFrame 
       type="pdf" 
       width="595" 
       height="841" 
       :config="{}"
       :info="{}"
       :encryption= "{}"  >
```

## PDF Size

* height: The height of the PDF in pixels.
* width: The width of the PDF in pixels.


## Config Object:
The config object allows for global PDF settings across all pages:
```Javascript
config: {
	margin: <number>. // Page margin in pixel
	margins: {
		top: <number>. // Page top margin in pixel
		bottom: <number>. // Page bottom margin in pixel
		left: <number>. // Page left margin in pixel
		right: <number>. // Page right margin in pixel
	}
	defaultFont: <string>. //default font
	fontRegister: {
		fontName: <font Path> 
	}
    }
```

## Metadata:
You can set the metadata for the PDF document as follows:
```Javascript
info: {
	title: <string>.  // Title of the PDF document
	author: <string>.  // Author of the PDF document
	subject: <string>. // Subject of the PDF
	keywords: <string>. // PDF keywords
	creationDate: <string>. // Creation Date Time
    }
```
## Encryption
To enable PDF encryption:
```Javascript
encryption: {
	userPassword: <string>
    }
```

## Canvas Configurations
For configuring Canvas within the pdfFrame component:

```Javascript
<pdfFrame 
       type="canvas" 
       width="595"  // Optional. if not set, parent height, and width will be considered.
       height="841" // Optional. if not set, parent height, and width will be considered.
       :config="{}" 
>
```
