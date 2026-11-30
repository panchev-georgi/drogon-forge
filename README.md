# Drogon Forge 🐉
Recipes for packaging the [Drogon framework](https://drogon.org/) for [Pixi](https://pixi.prefix.dev/latest/).
### Why?
Pixi is a package manager designed on the structure of Conda with additional features. Currently, there are not many packages available, especially in the web development sphere. See the [Conda/Mamba migration page](https://pixi.prefix.dev/latest/switching_from/conda/) for more details about benefits of the Pixi ecosystem.
## Usage
Before building, install the [Pixi package manager](https://pixi.prefix.dev/latest/) as well as `rattler-build` using the following command,
```bash
pixi global install rattler-build
```
Then, build the framework into a package:
```bash
rattler-build --build ./recipe.yaml
```
## Limitations
Currently the recipe only supports Linux on x86-64. Based on dependencies, it should work on other Linux target platforms but this has been untested. More work is needed to support Windows.

### Contributing
If you are willing to fix any bugs or add further support, please create an issue or a pull request.
