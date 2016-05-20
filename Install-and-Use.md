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



