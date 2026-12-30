# Licences des composants tiers (DIF-03)

Écrit le 27/10/2026, mis à jour le 24/12/2026, d'après le code (`frontend_ui/*.py`, `re-play.spec`, `docs/FFMPEG.md`) et les
paquets installés sur le poste de développement. **Ce n'est pas un avis juridique** : les licences et les versions changent.
re-play lui-même est distribué sous **Apache 2.0** (fichiers `LICENSE` et `NOTICE`, depuis le 28/10/2026).

## 1. Ce qui est embarqué dans un paquet (PyInstaller, `re-play.spec`)

| Composant | Rôle | Licence | Ce que ça demande | Compatible Apache 2.0 ? |
|---|---|---|---|---|
| **PySide6 / Qt 6** (QtCore, Widgets, Gui, Multimedia, Network, OpenGL, OpenGLWidgets, Svg) | interface | **LGPL v3** (ou GPL / commerciale) | joindre le texte de la LGPL v3 et la mention ; Qt est lié **dynamiquement** (DLL / .so / .dylib séparées dans le dossier du paquet : l'utilisateur peut les remplacer) ; ne pas interdire la rétro-ingénierie pour le débogage de cette liaison | oui, en liaison dynamique |
| **PyOpenGL** | affichage OpenGL | BSD-3 | garder la mention | oui |
| **OpenImageIO** | lecture des images (EXR…) | Apache 2.0 (3.x ; BSD-3 pour les 2.x) | garder les mentions | oui |
| **OpenColorIO** (PyOpenColorIO) | couleur OCIO / ACES | BSD-3 | garder la mention | oui |
| **NumPy** | calcul | BSD-3 | garder la mention | oui |
| **OpenCV** (`opencv-python`, cv2) | lecture de secours, images | Apache 2.0 | garder la mention. Le *wheel* embarque lui-même une FFmpeg et, selon la variante, Qt : voir § 3, point 2 | oui |
| **PyAV** (`av`) | vidéo 10 bits, alpha, timecode | BSD-3 (le code Python) ; FFmpeg embarquée : LGPL v3 avec le PyAV reconstruit (§ 3, point 1) | garder la mention ; texte de la LGPL v3 ; dire où prendre les sources de la FFmpeg embarquée | oui avec le PyAV reconstruit ; **non** avec celui de PyPI (§ 3) |
| **gazu** (Kitsu) | connecteur Kitsu | LGPL v3 | texte de la licence, mention ; module Python importé (liaison « dynamique » au sens Python), remplaçable car le dossier du paquet le contient en clair | oui, à documenter |
| **keyring** | trousseau du système | MIT | garder la mention | oui |
| **openpyxl** (et `et_xmlfile`) | tableaux Excel : listes, briefs, suivi client, devis | MIT | garder la mention (métadonnées du module livrées) | oui |
| **pypdf** | lecture des devis PDF | BSD-3 | garder la mention (métadonnées du module livrées) | oui |
| **pyaaf2** (`aaf2`) | lecture des montages AAF | MIT | garder la mention (métadonnées du module livrées) | oui |
| **Pillow** | textes incrustés, images collées | MIT-CMU (HPND, permissive) | garder la mention | oui |
| **mcp** (SDK Python du serveur MCP) | serveur pour les IA | MIT | garder la mention | oui |
| **shotgun_api3** | connecteur ShotGrid | licence « BSD-like » de Autodesk | garder sa licence | oui |
| **PyYAML** | réglages YAML | MIT | garder la mention | oui |
| **PyInstaller** (outil de construction) | fabrique le paquet | GPL v2 **avec exception** pour le programme construit | rien pour le paquet : l'exception permet de choisir n'importe quelle licence | oui |
| **pybind11** (module C++ facultatif) | module `light_player_core` | BSD-3 | garder la mention | oui |
| **ffmpeg / ffprobe** (programme séparé, dossier `ffmpeg/` du paquet Windows) | exports, transcodage | **LGPL** (builds sans x264 / x265 ; version exacte dans `ffmpeg/LISEZMOI.txt`) | texte de la licence fourni (`LICENSE-ffmpeg-LGPL.txt`), indication de la source (`LISEZMOI.txt`) ; programme **séparé**, remplaçable par `REPLAY_FFMPEG` (`docs/FFMPEG.md`) | oui |
| **OpenH264** (dans le ffmpeg LGPL) | encodeur H.264 logiciel | BSD-2 | mention ; voir « brevets » plus bas | oui |
| **uv** (Astral, programme séparé, dossier `uv/` du paquet) | installe à la demande le Python à part des plug-ins IA (masque intelligent) | MIT ou Apache 2.0 | mention (`uv/LISEZMOI.txt`) ; PyTorch, SAM 2 et le modèle ne sont PAS livrés : téléchargés par l'utilisateur, sur confirmation | oui |

## 2. Importés seulement si présents (jamais obligatoires, installés par l'utilisateur)

| Composant | Licence | Remarque |
|---|---|---|
| `ftrack_api` | Apache 2.0 | si un paquet l'embarque : garder sa licence (connecteur expérimental, lecture seule) |
| `requests` | Apache 2.0 | |

Nuke, Hiero, Resolve, Blender, ComfyUI, After Effects, Photoshop… : **pas embarqués**. re-play ne fait que les détecter et les
lancer ; leurs licences sont celles de l'utilisateur. Les scripts du dossier `pipeline/` (plugins Nuke / Hiero / After Effects)
sont du code de re-play (Apache 2.0).

## 3. Points particuliers

1. **PyAV et x264 / x265.** Le *wheel* `av` publié sur PyPI embarque `libx264` et `libx265` (GPL v2+) : un paquet construit avec
   lui n'est **pas** diffusable sous Apache 2.0. Depuis le 30/10/2026, re-play reconstruit PyAV sur une FFmpeg LGPL, pour
   Windows, Linux et Mac (`tools/construire_pyav_lgpl_*`, `docs/PYAV_LGPL.md`), et les scripts de construction le prennent par
   `AV_WHEEL=<wheel>` (sur Mac : installé avant la construction).
   Ce que les scripts refusent : `build_appimage.sh` et `build_mac.sh` s'arrêtent sur un PyAV avec x264 / x265 ; la variante
   testeur est contrôlée après construction par `tools/verifier_paquet.py`, qui la refuse. `build_win.bat` sans `AV_WHEEL`
   avertit seulement : un paquet fait ainsi ne doit pas être diffusé. Contrôle à la main : `python tools/verifier_paquet.py --av`
   (PyAV installé) ou `python tools/verifier_paquet.py <dossier du paquet>`.
2. **OpenCV** : le *wheel* `opencv-python` redistribue sa propre FFmpeg ; les licences sont dans `cv2/LICENSE-3RD-PARTY.txt`,
   embarqué avec lui.
3. **Qt (LGPL v3)** : le texte de la licence est dans le paquet (`LICENSE-LGPL-3.0.txt`, déposé le 30/10/2026) ; ce programme
   utilise Qt sous licence LGPL v3, les bibliothèques Qt sont des fichiers séparés du paquet et peuvent être remplacées. Aucun
   module Qt « GPL seulement » n'est importé.
4. **Textes de licence dans le paquet** : `re-play.spec` copie `LICENSE`, `NOTICE`, `LICENSE-LGPL-3.0.txt` et ce fichier
   (`docs/`) dans tout paquet (`tools/ffmpeg_paquet.licences_datas`), et `tools/verifier_paquet.py` refuse un paquet sans eux.
   UPX est désactivé (bibliothèques LGPL remplaçables telles quelles).
5. **Brevets vidéo (H.264, HEVC, AAC)** : une licence logicielle ne les couvre pas. Le ffmpeg LGPL de re-play n'a ni x264 ni
   x265 (`docs/FFMPEG.md`) : il encode en H.264 par le matériel, ou par OpenH264.
6. **Images, logo, polices** : droits du logo (le chien) notés comme réglés le 28/10/2026 ; film de démonstration crédité dans
   `NOTICE` ; les polices du système ne sont pas embarquées.
7. **Marques** : le nom « re-play » est retenu depuis le 27/10/2026 ; aucune recherche d'antériorité n'est annoncée ici.

## 4. En résumé

- Le **code de re-play** est sous Apache 2.0 ; ce qu'il importe est sous licence permissive ou LGPL (liaison dynamique).
- Un **paquet binaire** n'est diffusable qu'avec le PyAV reconstruit sans x264 / x265 (§ 3, point 1).
