<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
    <img src="docs/images/banner-light.svg" width="100%" alt="IFC-Examples. Openly licensed IFC models just as they were published. Sample models for the browser app Dataspatium.">
  </picture>
</p>

<p align="center">
  More repositories about IFC:<br>
  <a href="https://github.com/marwiss/Dataregium"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/repos/dataregium-dark.svg"><img src="docs/images/repos/dataregium-light.svg" height="36" alt="Dataregium"></picture></a>
  <a href="https://github.com/marwiss/Dataspatium"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/repos/dataspatium-dark.svg"><img src="docs/images/repos/dataspatium-light.svg" height="36" alt="Dataspatium"></picture></a>
  <a href="https://github.com/marwiss/IFC-3Way-Merge"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/repos/ifc-3way-merge-dark.svg"><img src="docs/images/repos/ifc-3way-merge-light.svg" height="36" alt="IFC-3Way-Merge"></picture></a>
  <a href="https://github.com/marwiss/IFC-DB"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/repos/ifc-db-dark.svg"><img src="docs/images/repos/ifc-db-light.svg" height="36" alt="IFC-DB"></picture></a><br>
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/repos/ifc-examples-dark.svg"><img src="docs/images/repos/ifc-examples-light.svg" height="36" alt="IFC-Examples"></picture>
  <a href="https://github.com/marwiss/IFC-Model-Ops"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/repos/ifc-model-ops-dark.svg"><img src="docs/images/repos/ifc-model-ops-light.svg" height="36" alt="IFC-Model-Ops"></picture></a>
  <a href="https://github.com/marwiss/IFC-Schema-Viewer"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/repos/ifc-schema-viewer-dark.svg"><img src="docs/images/repos/ifc-schema-viewer-light.svg" height="36" alt="IFC-Schema-Viewer"></picture></a>
</p>

A mirror of openly licensed IFC models that the browser app [Dataspatium](https://github.com/marwiss/Dataspatium) offers as
sample models (try it at [client.opencdeserver.org](https://client.opencdeserver.org)). These models cannot be fetched by a browser straight from where they are published. The source sites either
send no CORS header or publish the models only inside large zip archives.

- **Every file is byte for byte the file its authors published.** Nothing is changed. A model packed in a zip archive at
  the source is stored here unpacked, as the archive held it.
- **Each file keeps its authors' licence and terms.** They are named below. This repository adds nothing of its own to the
  models and claims no rights in them.
- **Dataspatium fetches a file only when the user asks for it.** It asks first, uses the address of a pinned commit, checks
  the SHA-256 below before use, and shows the licence and the attribution when the model is opened.

## KIT (Karlsruhe Institute of Technology)

Terms, from <https://www.ifcwiki.org/index.php?title=Template:Example-Source>, read 2026-12-19:

> These examples are made by the Institute for Applied Computer Science (IAI) at the Karlsruhe Institute of Technology (KIT),
> and are for unrestricted use. If you use these examples for publications, please provide the following source: Institute
> for Automation and Applied Informatics (IAI) / Karlsruhe Institute of Technology (KIT) or Institut für Automation und
> angewandte Information / Karlsruher Institut für Technologie

Source page: <https://www.ifcwiki.org/index.php?title=KIT_IFC_Examples>

| File | Schema | Bytes | SHA-256 | Source |
|---|---|---|---|---|
| `kit/AC20-Institute-Var-2.ifc` | IFC4 | 10 934 237 | `cfb2124497b25d9a72101075e84be0feb44ff669cb1bd3251be11efebeea945c` | `AC20-Institute-Var-2.ifc` on the source page |
| `kit/AC-20-Smiley-West-10-Bldg.ifc` | IFC4 | 6 109 213 | `26734e67bdc0fd2ab30cb560bddc279a0a4f23eb4d28861509524e4bbe201c48` | unpacked from `AC-20-Smiley-West-10-Bldg.zip` (1 280 471 bytes, SHA-256 `b63301362117534946856474c32577261ab8e7ce1098a881f759f5fd3b4acb29`) |

## BIM4LCA (Nordic Innovation)

> BIM4LCA BIM Files © 2024 by Nordic Innovation an organisation under the Nordic Council of Ministry is licensed under CC
> BY-SA 4.0.

- **Source:** <https://www.nordicsustainableconstruction.com/knowledge/2024/august/bim4lca-files>. The models are
  described in the report "BIM for Building LCA" (<https://pub.norden.org/us2024-439/>).
- **Authors** according to the report: Huvila Oy (architecture), Gravicon (structure) and Granlund (building services). VTT
  led the project.
- **Licence:** Creative Commons Attribution-ShareAlike 4.0 International. The full text is in
  [`bim4lca/LICENSE`](bim4lca/LICENSE) and at <https://creativecommons.org/licenses/by-sa/4.0/>.
- **Share-alike:** an adapted version of these models may be shared only under the same licence, CC BY-SA 4.0, with a note
  of what was changed.

The files are unchanged and were unpacked from the source's `ARCH.zip`, `STRUCTURAL.zip` and the electrical archive. Their
headers and property sets hold the source's own data, including the names of the people and tools that made them.

| File | Schema | Bytes | SHA-256 |
|---|---|---|---|
| `bim4lca/ARK_NordicLCA_Housing_Timber_As-built_Archicad.ifc` | IFC4 | 11 469 393 | `4ee7ebc8a960ffb930349d14fb6c47fa912000781b469e45d17618ecbb31732d` |
| `bim4lca/ARK_NordicLCA_Office_Terrain_Concrete_BuildingPermit_Archicad.ifc` | IFC4 | 190 787 | `525511ba8c6fab0df2c6eca302cffd85320da1806180c2d3d7eeb5d4ec37f5b1` |
| `bim4lca/STRUC_NordicLCA_Housing_Timber_BuildingPermit.ifc` | IFC4 | 1 926 780 | `26aad2086dc1b7328f2dfde9f088f35d4db743aef5346a7d8e921e5e2d37904f` |
| `bim4lca/STRUC_NordicLCA_Office_Concrete_BuildingPermit.ifc` | IFC4 | 3 244 855 | `c36f33de483c6c0aa9917d281dbbdff0727ca051c586922463277e59fd59801b` |
| `bim4lca/STRUC_NordicLCA_Office_Timber_BuildingPermit.ifc` | IFC4 | 2 459 650 | `3beff5c872c55184e0747e5c5faf17bbb5cd6877d8a26a653c4be98a3bf7c25d` |
| `bim4lca/ELE_NordicLCA_Housing_Timber_BuildingPermit.ifc` | IFC4 | 1 440 329 | `f9d60d9facd0d3bfbb3066e0797fce16763134bcadb4510f3f66a4ac44ef915d` |

## Removal

If you are an author of one of these models and want it taken down, open an issue and it will be removed.
