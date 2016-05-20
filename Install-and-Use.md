# Within a TypeScript project

1. **NPM Install**

    `npm install sp-pnp-js --save`

2. **Import to TypeScript file**

    `import pnp from "sp-pnp-js";`

3. **Begin using the API**

    `pnp.sp.web.get().then(...)`


You can also import parts of the library into your project to use them directly:

`import { objectIsNull } from "sp-pnp-js/lib/utils/args";`

`let b = objectIsNull(null); //true`


# From a Script Editor WebPart

1. **Download pnp.js from here ???

2. **Upload pnp.js to your site. In this example we will upload it to a  library called "Style Library"

3. Add a new file called testpnp.html to the same library with the following content.

`<script type="text/javascript" src="{PathToYourSite}/Style%20Library/pnp/pnp.js"></script>`

`<script type="text/javascript" src="{PathToYourSite}/Style%20Library/pnp/pnptest.js"></script>`

`<div id="main">`

`</div>`



