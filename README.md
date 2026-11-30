# Drogon Forge 🐉
Recipes for packaging the [Drogon framework](https://drogon.org/) for [Pixi](https://pixi.prefix.dev/latest/) on Linux x86-64.
### Why?
Pixi is a package manager designed on the structure of Conda (inheriting features such as environments) with better performance. Currently, there are not many packages available, especially in the web development sphere. See the [Conda/Mamba migration page](https://pixi.prefix.dev/latest/switching_from/conda/) for more details about benefits of the Pixi ecosystem.

The Drogon framework is a powerful concurrent HTTP framework with wide support platform support. It has minimal dependencies and an active contributor base that keeps updating the project every week.
## Usage
Before building, install the [Pixi package manager](https://pixi.prefix.dev/latest/) as well as `rattler-build` using the following command,
```bash
pixi global install rattler-build
```

Then, build the framework into a package:
```bash
rattler-build --build ./recipe.yaml
```

<img width="910" height="1011" alt="image" src="https://github.com/user-attachments/assets/5f600e84-63a9-4196-b760-cd6f21018b9a" />

> Screenshot of the build process.

## Limitations
Currently the recipe only supports Linux on x86-64. Based on dependencies, it should work on other Linux target platforms but this has been untested. More work is needed to support Windows.

### Contributing
If you are willing to fix any bugs or add further support, please create an issue or a pull request. Any issues not specific to the Pixi packaging process should be added to [Drogon's issues tracker](https://github.com/drogonframework/drogon/issues).
