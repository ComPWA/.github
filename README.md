# Public ComPWA GitHub profile

This repository manages the GitHub profile and issue and pull request templates for the [ComPWA Organization](https://github.com/ComPWA).

- [`profile/README.md`](./profile/README.md) is the profile content seen on the [ComPWA Organization page](https://github.com/ComPWA).

## Contributing

Install [`uv`](https://docs.astral.sh/uv) and install [`pre-commit-uv`](https://pypi.org/project/pre-commit-uv) as a tool:

```shell
uv tool install pre-commit --with pre-commit-uv --force-reinstall
```

Next, install the pre-commit hooks (see [`.pre-commit-config.yaml`](./.pre-commit-config.yaml))

```shell
pre-commit install --install-hooks
```

so that style checks are performed whenever you commit to this repository.
