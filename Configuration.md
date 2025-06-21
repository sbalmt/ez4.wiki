## Overview

By default **EZ4** looks for the configuration file named `ez4.project.js` in the project's root directory. To use a custom location, specify the CLI option `--project` (or just `-p`) with the new configuration file location.

### Example

```js
/**
 * @type {import('@ez4/project').ProjectOptions}
 */
export default {
  prefix: 'ez4',
  projectName: 'hello-world',
  sourceFiles: ['./src/service.ts'],
  stateFile: {
    path: 'ez4-deploy',
  },
  tags: {
    Owner: 'EZ4 Examples',
  },
};
```

### Configuration options

| Property       | Description                                                         |
| -------------- | ------------------------------------------------------------------- |
| prefix         | Prefix applied to all resources created by EZ4.                     |
| projectName    | Name used for all resources in the project.                         |
| debugMode      | Enables verbose logging for debugging purposes.                     |
| forceMode      | Forces operations, bypassing certain safety checks.                 |
| confirm        | If `true`, requires confirmation before deploying resources.        |
| sourceFiles    | List of source file paths that contains resources definitions.      |
| packageFile    | Path to a custom `package.json` file, if not using the default one. |
| stateFile      | Configurations for the state file.                                  |
| importProjects | Import other **EZ4** projects to share resources.                   |
| variables      | Object containing common variables for all resources.               |
| tags           | Object containing tags applied to all resources.                    |
