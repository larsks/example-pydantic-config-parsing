This repository contains an example of using [pydantic] for configuration file parsing.

[pydantic]: https://docs.pydantic.dev/latest/

We're using [uv] for dependency management, so first install `uv`:

[uv]: https://github.com/astral-sh/uv

    pip install uv

And then run the example:

    uv run parse_config_example.py

Or run the tests:

    uv run pytest
