| Command                         | Example                               | Description                                        |
| :------------------------------ | :------------------------------------ | :------------------------------------------------- |
| `@mlflow-autmation autoformat`  | -                                     | Autoformat the PR code.                            |
| `/cross-version-test <flavors>` | `/cross-version-test sklearn,xgboost` | Run cross-version tests for the specified flavors. |
| `/crt <flavors>`                | `/crt sklearn,xgboost`                | Alias for `/cross-version-test`.                   |

- Only maintainers can trigger these commands for security purposes.