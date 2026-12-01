# VarLight

Fork de VarLight 1.8.3 (shawlaf). Dépôt : https://github.com/Beyond-TheSeas/VarLight-BTS Le plugin transforme un bloc ordinaire en source de lumière, avec des commandes de sauvegarde, de remplissage et de permission.

Ce dossier cible Minecraft 1.12.2 : l'adaptateur NMS est `v1_12_R1`. Des jars locaux portent la mention d'optimisation au déchargement de chunk. Ils ne sont pas versionnés.

La note d'origine est dans `README.upstream.md`. Projet amont : [VarLight](https://www.spigotmc.org/resources/varlight.65268/).

## Version

1.8.3 (artefact compilé et nom du dossier). `Core/resources/plugin.yml` laisse la version au script de build.

## Dépendances

- Souples : Multiverse-Core, LightAPI. LightAPI sert surtout à partir de Minecraft 1.14. Sur 1.12.2, l'adaptateur NMS du dossier suffit.
- Compilation : Ant (`build.xml`, `build_core.cmd`).
