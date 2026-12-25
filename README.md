# Modded Minecraft recipe calculator

<p>
<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/hero-tall-dark.svg"><source media="(max-width: 600px)" srcset="docs/img/hero-tall-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/img/hero-wide-dark.svg"><img src="docs/img/hero-wide-light.svg" width="100%" alt="A cube made of points that splits into three smaller cubes and then into seven small ones, the raw materials."></picture>
</p>

In a modpack, one machine can take dozens of recipes stacked inside each other. This tool reads the recipes of your own pack, follows them down to the bottom, and tells you what to gather.

## Example

Two stone pickaxes:

```bash
PYTHONPATH=src python -m mcbom.cli.main minecraft:stone_pickaxe -n 2 --datapack-path instance --diagram
```

It prints the raw materials and every step as JSON, and with `--diagram` a Mermaid chart that GitHub can draw:

```mermaid
flowchart LR
  n1["minecraft:stone_pickaxe"]
  n2["minecraft:cobblestone"]
  n3["minecraft:stick"]
  n4["minecraft:oak_planks"]
  n5["minecraft:oak_log"]
  n2 -- x6 --> n1
  n3 -- x4 --> n1
  n4 -- x2 --> n3
  n5 -- x0.5 --> n4
```

So: 6 cobblestone and half an oak log.

## Use it

The command line tool needs Python 3.11 or newer and nothing else.

- `--datapack-path` is your instance's `minecraft` folder. Recipes are read from the datapacks in it and from the mod JARs in `mods`.
- `-n` is how many you want. `--cube 3` means a full 3 × 3 × 3 block, so 27.
- `-o plan.json` writes the result to a file.

There is also a small web page. Set the folder, start it, and open <http://localhost:8000/ui>:

```powershell
$env:MCBOM_INSTANCE_HOST="C:/path/to/your/instance/minecraft"
docker compose up -d --build
```

## Good to know

- When several items fit a recipe slot, the first one is used. You cannot choose yet.
- Recipes that exist only inside a mod's code, and not as a file, are not found.

## Read more

- [Where recipes come from, and how to find yours](docs/details.md#where-do-recipes-come-from)
- [The API](docs/details.md#api-synchronous-calculate-endpoint) and [what is planned](docs/details.md#roadmap--todos)

MIT licensed.
