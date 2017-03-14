Every block has file in its directory named `block.yaml`. It contains the block's configuration:

```yaml
name: hotel
title: Hotel card
owner: johndoe
platforms:
    default: desktop
    only:
        - desktop
        - tablet
```

This configuration consists of the following fields:

- `name` — block's formal name to use in code.

- `title` — block's informal, probably more descriptive name (optional).

- `owner` — block's author and maintainer.

- `platforms`:

    - `default` — default platform shown when opening the documentation.

    - `only` - a list of platforms the block is defined for.