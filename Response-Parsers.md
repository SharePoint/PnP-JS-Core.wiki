Under the hood the library makes use of parser classes to handle converting the response object returned by fetch into the result. Each of the methods of the Queryable (get, post, patch, delete) also takes an optional parser argument. It is highly likely you will not need to write a custom parser, but this article outlines the process if you do.

## What's Included

The default parser, ODataDefaultParser, is used for all requests by default (except a few special cases). It will check the response for an error and then parse the response body as JSON. You can use it directly by importing it, but there is no need as it is the default. But if you wanted to it would look like the below and match the result you get by passing nothing.

```
import { ODataDefaultParser  } from "sp-pnp-js";

pnp.sp.web.lists.getByTitle("rapidadd").items.get(new ODataDefaultParser()).then(result => {
   console.log(result);
});
``` 



    ODataRaw,
    ODataValue,
    ODataEntity,
    ODataEntityArray,
    TextFileParser,
    BlobFileParser,
    BufferFileParser,
    JSONFileParser