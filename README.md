# Josi for Unraid

Unraid templates for [Josi](https://heyjosi.com), a self-hosted AI executive assistant for a household or a team.

| Template | What it is | Size |
|---|---|---|
| `templates/josi.xml` | **Josi**: Josi plus Ollama and Josi's own language model in one container | about 23 GB |
| `templates/josi-server.xml` | **Josi-Server**: only Josi; you pick your own model server or a provider in setup | about 5 GB |

## Install

Install **Josi** or **Josi-Server** from Community Apps, set **Address of this server** to your Unraid IP address, and apply. After about two minutes open the WebUI: the first time, Josi starts its setup by itself.

Before you start: Unraid 7, the array started, Docker turned on, and a Docker vDisk of at least 60 GB for the all-in-one container.

## Graphics card (Josi, the all-in-one container)

- **NVIDIA:** install the *Nvidia Driver* plugin, set **Graphics: NVIDIA** to `all` and add `--runtime=nvidia` to Extra Parameters.
- **AMD or Intel:** set **Graphics: AMD or Intel** to `/dev/dri` (and **AMD compute** to `/dev/kfd` for AMD).
- A graphics chip built into the processor is ignored by Ollama unless you set **Use the processor's graphics chip** to `1`.
- The card must not be given to a virtual machine (VFIO-PCI).

## Backups

Josi copies its nightly and one-click backups to the **Backups** folder. In Josi, open Administration, Backups and set a backup password.

## Notes

The images are built by the Josi project and hosted on [Amazon ECR Public](https://gallery.ecr.aws/g3p9e4y8). One command also installs either of them on any Docker machine, see [heyjosi.com](https://heyjosi.com). Josi is beta software.

## Licence

These templates are MIT licensed (see `LICENSE`). Josi itself is AGPL-3.0.
