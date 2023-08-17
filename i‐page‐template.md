The i-page-template element in the pdfFrame syntax is a powerful and flexible component for defining reusable page layouts and styles. It's a key feature for managing consistent designs across multiple pages within a PDF document.

## Definition and Usage
The i-page-template element allows you to create a template with predefined styles, layouts, and components that can be applied to individual pages using the p-template attribute.

### Attributes
* id: Uniquely identifies the template, enabling it to be referenced by pages.

**Example**

```html
<i-page-template id="temp-1">
    <i-rect :x="0" :y="0" :width="595" :height="841" :style="{ fillStyle:'#ffffff' }"></i-rect>
    <i-text :x="30" :y="30" :text="'Header Text'" :width="530" :style="{font: '15px Arial'}"></i-text>
    <i-text :x="30" :y="810" :text="'Footer Text'" :width="530" :style="{font: '15px Arial'}"></i-text>
</i-page-template>
```

## Functionality
1. Reusable Layout: By defining a page template, you can ensure that multiple pages have the same layout, such as headers, footers, margins, and background styles. This ensures consistency across the document.

2. Styling: You can include specific styling attributes within the template, like fonts, colors, and alignments, to create a unified look and feel.

3. Content Insertion: You can use placeholders or specific child elements within the template to define where content will appear, providing structure to each page.

4. Referencing: Pages within the PDF can reference the template by its unique ID using the p-template attribute. This creates a connection between the page and the template, ensuring that the layout and styles are applied.


## Benefits
1. Maintainability: Using a template for common page elements makes it easier to manage and update the design. Changes made to the template are automatically reflected across all pages that reference it.

2. Efficiency: Reduces duplication and redundancy in code by providing a single source for common elements.

3. Flexibility: Templates can be used in various ways throughout the document, allowing for different content to be presented with a consistent design.
