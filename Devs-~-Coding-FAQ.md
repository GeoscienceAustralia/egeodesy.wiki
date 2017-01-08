# Imports

Import the directory (under `node_modules`) that contains the `package.json` and NOT the `.d.ts` file.  This is not a problem in production (and with IntelliJ's intellisense) but it fails in testing due to the nit-picky configuration that is required.

eg.

```
import { DatepickerModule } from 'ng2-bootstrap';
```
