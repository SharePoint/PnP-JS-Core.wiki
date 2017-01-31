The ability to attach file to list items allows users to track documents outside of a document library. You can use the PnP JS Core library to work with attachments as outlined below.

## Get attachments

```TypeScript
import pnp from "sp-pnp-js";

// get all the attachments
pnp.sp.web.lists.getByTitle("MyList").items.getById(1).attachmentFiles.get().then(v => {

    console.log(v);
});

// get a single file by file name
pnp.sp.web.lists.getByTitle("MyList").items.getById(1).attachmentFiles.getByName("file.txt").get().then(v => {

    console.log(v);
});

// select specific properties using odata operators
pnp.sp.web.lists.getByTitle("MyList").items.getById(1).attachmentFiles.select("ServerRelativeUrl").get().then(v => {

    console.log(v);
});
```

## Add an Attachment

You can add an attachment to a list item using the add method. This method takes either a string, Blob, or ArrayBuffer.

```TypeScript
import pnp from "sp-pnp-js";

let item = pnp.sp.web.lists.getByTitle("MyList").items.getById(1);

item.attachmentFiles.add("file2.txt", "Here is my content").then(v => {

    console.log(v);
});
```

## Read Attachment Content

You can read the content of an attachment as a string, Blob, ArrayBuffer, or json using the methods supplied.

```TypeScript
import pnp from "sp-pnp-js";

pnp.sp.web.lists.getByTitle("MyList").items.getById(1).attachmentFiles.getByName("file.txt").getText().then(v => {

    console.log(v);
});

// use this in the browser, does not work in nodejs
pnp.sp.web.lists.getByTitle("MyList").items.getById(1).attachmentFiles.getByName("file.mp4").getBlob().then(v => {

    console.log(v);
});

// use this in nodejs
pnp.sp.web.lists.getByTitle("MyList").items.getById(1).attachmentFiles.getByName("file.mp4").getBuffer().then(v => {

    console.log(v);
});

// file must be valid json
pnp.sp.web.lists.getByTitle("MyList").items.getById(1).attachmentFiles.getByName("file.json").getJSON().then(v => {

    console.log(v);
});
```

## Update Attachment Content

You can also update the content of an attachment. This API is limited compared to the full file API - so if you need to upload large files consider using a document library.

```TypeScript
import pnp from "sp-pnp-js";

let item = pnp.sp.web.lists.getByTitle("MyList").items.getById(1);

item.attachmentFiles.getByName("file2.txt").setContent("My new content!!!").then(v => {

    console.log(v);
});
```

## Delete Attachment

```TypeScript
import pnp from "sp-pnp-js";

let item = pnp.sp.web.lists.getByTitle("MyList").items.getById(1);

item.attachmentFiles.getByName("file2.txt").delete().then(v => {

    console.log(v);
});
```

