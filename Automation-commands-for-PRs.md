| Command                         | Example                               | Description                                        |
| :------------------------------ | :------------------------------------ | :------------------------------------------------- |
| `@mlflow-automation autoformat`  | -                                     | Autoformat the PR code.                            |
| `/cross-version-test <flavors>` | `/cross-version-test sklearn,xgboost` | Run cross-version tests for the specified flavors. Add the `enable-dev-tests` label to your PR to test dev versions as well. |
| `/cvt <flavors>`                | `/cvt sklearn,xgboost`                | Alias for `/cross-version-test`.                   |

- **Before running these commands on a contributor's PR, ensure to thoroughly review the PR for any potential malicious code.**
- Only maintainers can trigger these commands for security purposes.