# railsbox-assets

Hébergement statique des **rootfs de base** de [railsbox](https://github.com/pinfada/railsbox) :
des systèmes de fichiers Linux i386 complets, servis à des navigateurs qui y
font tourner de vraies applications Rails.

Ce dépôt ne contient pas de code. Sa branche `gh-pages` est produite
automatiquement par le workflow « Publier la base » de railsbox, et son
contenu est **entièrement régénéré** à chaque publication : n'y modifiez rien
à la main.

**→ [pinfada.github.io/railsbox-assets](https://pinfada.github.io/railsbox-assets/)**
recense les versions disponibles et les adresses exactes.

## Ce qu'une version contient

```
base-3.3/
├── base-3.3-<début>-<fin>.ext2.zst   rootfs découpé en morceaux, compressés
├── base-3.3.ext2-parts.json          inventaire : taille totale, taille de morceau
├── base-3.3-vmlinuz                  noyau Linux i386
├── base-3.3-initrd                   initrd
└── base-3.3-state.bin.gz             instantané mémoire post-démarrage
```

Le rootfs pèse 1,45 Go, mais **363 morceaux de 4 Mio compressés en zstd** n'en
publient que 333 — et un visiteur n'en télécharge qu'une trentaine, ceux que
son noyau touche réellement. v86 sait lire ce format nativement (`use_parts`) :
il calcule le nom du morceau contenant l'offset demandé et ne va chercher que
celui-là. Rien n'est réassemblé côté navigateur.

L'instantané `-state.bin.gz` **ne sert pas au visiteur** — il restaure le delta
de son application. Il n'est consommé que par la CI d'un mainteneur, au moment
de capturer ce delta.

## Immuabilité

Une version publiée **n'est jamais réécrite**. Une correction produit une
nouvelle version, et les précédentes restent en place : une démonstration
épinglée sur `base-3.3` continue de fonctionner le jour où `base-3.4` paraît.
Le workflow de publication refuse d'écraser une version existante.

C'est aussi pourquoi la branche est reposée en un commit unique à chaque
publication, en conservant les versions antérieures : l'historique ne grossit
pas, mais rien ne disparaît.

## Réassembler un rootfs

La CI d'un mainteneur doit booter sur **exactement** les octets que le visiteur
lira — un ext2 refabriqué localement aurait d'autres UUID et horodatages, et
l'instantané capturé dessus embarquerait un cache de blocs divergent. On repart
donc des octets publiés :

```bash
node tools/build-v86-image/assemble-artifact.mjs \
  https://pinfada.github.io/railsbox-assets/base-3.3/base-3.3.ext2.zst \
  --out base-3.3.ext2
```

## Ce qu'il y a dans une base

Debian bookworm i386, Ruby compilé depuis les sources, Redis, les
bibliothèques système des gems natives courantes, et le démon du pont série.
**Aucune application** : celle-ci vit sur un disque séparé, apporté par la
sandbox.

Les clés de session et de chiffrement sont figées dans la base, donc communes
à toutes les sandboxes qui en dérivent, et publiques. C'est sans conséquence
pour une démonstration jetable dont le visiteur est déjà root dans sa propre
VM — mais ce sont, littéralement, des secrets connus de tous : n'en dérivez
rien.

## Licence

MIT, comme railsbox. Les composants embarqués gardent la leur (Debian, Ruby,
Redis).
