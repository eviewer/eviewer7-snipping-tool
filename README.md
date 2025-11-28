# **eViewer Snipping Documents Sample**

The **eViewer Snipping Tool Sample** is a lightweight, client-side
application designed to demonstrate how users can capture and extract
specific portions of a document directly within the eViewer interface.
With this feature, users can quickly select an area on a page, generate
an image preview of the selected region, and use it further- making it
especially useful for gathering references or highlighting important
details.

This sample runs entirely on the client side with no backend services
involved, allowing developers to integrate snipping features seamlessly
into their own environments.

## **Set up eViewer v7**

Follow the steps below to run the eViewer Snipping Tool Sample:

-   Clone this repository and host it via an HTTP server.

-   Download the viewer static files from the [eViewer7 npm
    repo](mailto:(https://www.npmjs.com/package/@mstechusa/eviewer7))
    into the **viewer** folder. All viewer files should be placed in the
    root viewer folder.

-   Open the **eViewerPage.html** file in your browser to launch the
    viewer.

## **Using the Snipping Tool in eViewer**

With the viewer loaded, follow these steps to explore the snipping
capabilities:

-   Open any document in the eViewer.

-   Locate the **Snipping Tool** option in the top toolbar- this
    activates the selection mode.

-   Click and drag across the document to draw a rectangular selection.

-   Once the selection is made, the tool will generate an image preview
    of the selected region.

-   You may choose to copy or reuse the snipped image based on your
    requirements.

-   The snipping overlay can be resized or repositioned before
    finalizing the capture.

![](https://eviewer.net/wp-content/uploads/2025/11/Snipping-Document.png)

The feature is designed to provide a smooth and intuitive screen-capture
workflow directly inside the viewer.

## **Snipping Tool via APIs**

The top control section of this sample highlights how developers can
interact with the snipping functionality using eViewer's API layer. This
button demonstrates how snipping operations can be initiated
programmatically.

![](https://eviewer.net/wp-content/uploads/2025/11/Snipping-Document-API.png)

-   [**snipArea**](https://eviewer.net/developer-guide/#Snip_Area)
    allows you to activate snipping mode, define a snip region, and
    extract the selected area as an image.

-   [**pastePage**](https://eviewer.net/developer-guide/#Paste_Page)
    allows you to take the previously snipped (captured) area and insert
    it back into the same document or another document, making it easy
    to reuse or reorganize snipped content.

For detailed information on API methods, parameters, and integration
examples, please refer to the official developer documentation:
<https://eviewer.net/developer-guide/>

## **API Implementation Code**

This section of the sample includes JavaScript functions that
demonstrate how snipping actions are executed within the viewer.
Developers can use this code base as a reference for integrating
snipping features into their own document solutions.

## API Implementation Code

```javascript
function snipPageArea() {
  let inputData = {
    pageNo: "1",
    startX: "55",
    endX: "650",
    startY: "126",
    endY: "500",
  };

  eViewerObj.editingService.snipArea(inputData);
}

function pasteSnippedPage() {
  eViewerObj.editingService.pastePage().then((response) => {
    eViewerObj.documentService.getCurrentPage().then((currentPage) => {
      console.log("currentPage After pastePage: ");
      console.info(currentPage);
    });
    console.log("pastePage: " + response);
  });
}
```
## **Try the Demo**

Experience the Snipping Tool in action:

[Live
Demo](https://mst2019b2.eastus.cloudapp.azure.com:8443/eviewer7-snipping-tool)

## **License**

A valid license key is provided by **MST**.

For additional details or licensing assistance, please contact:
<info@ms-technology.com>
