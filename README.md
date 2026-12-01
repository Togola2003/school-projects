# Projets d'école · EIGSI

> Des projets plus courts, menés en cours, qui couvrent la CAO, la simulation, l'embarqué et le logiciel.

**Fiches détaillées sur mon portfolio :** [robot désinfecteur](https://togola-portfolio.vercel.app/fr/projects/robot-desinfecteur) · [TIRA](https://togola-portfolio.vercel.app/fr/projects/tira-thermographie-infrarouge-active) · [parking intelligent](https://togola-portfolio.vercel.app/fr/projects/parking-intelligent)

| Projet | Année | Domaine | Outils |
|---|---|---|---|
| [Robot mobile de désinfection des sols](#robot-mobile-de-désinfection-des-sols) | 2025 | robotique, embarqué, CAO | Arduino (C++), FreeCAD, ANSYS Workbench |
| [TIRA · thermographie infrarouge active](#tira--thermographie-infrarouge-active) | 2025-2026 | simulation, contrôle non destructif | COMSOL Multiphysics |
| [Parking intelligent](#parking-intelligent) | 2023 | embarqué | Arduino, Tinkercad |
| Base de données e-commerce | | logiciel | PostgreSQL, Flask |

---

## Robot mobile de désinfection des sols

Prototype Arduino d'un robot autonome qui avance, détecte les obstacles et injecte périodiquement un mélange d'eau et de nettoyant, suivi d'une serpillière.

| | |
|---|---|
| Contexte | École, 2025 · équipe : `[À COMPLÉTER PAR NLT]` |
| Mon rôle | `[À COMPLÉTER PAR NLT]` |
| Stack | Arduino (C++) · FreeCAD · ANSYS Workbench |

- Programmation Arduino en C++ : moteurs, capteurs et injection du liquide.
- Détection d'obstacles par capteur ultrason et manœuvre automatique d'évitement.
- Moteurs à courant continu commandés par relais.
- Injection périodique gérée avec `millis()`, pour garder la détection active pendant les temporisations.
- Modélisation du châssis, du réservoir et des supports sous FreeCAD, vérification d'une pièce support sous ANSYS.

<table>
  <tr>
    <td width="33%"><img src="assets/desinfecteur-cao.webp" alt="Modèle 3D du robot de désinfection"></td>
    <td width="33%"><img src="assets/desinfecteur-cablage.webp" alt="Schéma de câblage Arduino du robot"></td>
    <td width="33%"><img src="assets/desinfecteur-ansys-deplacement.webp" alt="Simulation ANSYS du déplacement d'une pièce support"></td>
  </tr>
</table>

---

## TIRA · thermographie infrarouge active

Voir un défaut à l'intérieur d'une pièce sans l'ouvrir : on excite la pièce par une source d'énergie et on observe sa réponse thermique. Un défaut interne ne conduit pas la chaleur comme le matériau sain qui l'entoure : la zone au-dessus du défaut refroidit à une vitesse différente et le défaut devient visible en surface.

| | |
|---|---|
| Contexte | École, 2025-2026 · équipe : `[À COMPLÉTER PAR NLT]` |
| Mon rôle | `[À COMPLÉTER PAR NLT]` |
| Stack | COMSOL Multiphysics |

- Simulation électromagnétique et thermique couplée sous COMSOL Multiphysics.
- Modélisation du comportement thermique de la pièce et analyse de la signature des défauts.
- Ce que j'en retiens : la difficulté n'est pas le logiciel, c'est le couplage entre les deux physiques.

<table>
  <tr>
    <td width="50%"><img src="assets/tira-comsol-courants.webp" alt="COMSOL : densité de courant induite dans la pièce"></td>
    <td width="50%"><img src="assets/tira-comsol-champ.webp" alt="COMSOL : carte du champ magnétique autour de la pièce"></td>
  </tr>
</table>

---

## Parking intelligent

Comptage des places d'un parking avec des capteurs et affichage en temps réel sur un écran LCD.

| | |
|---|---|
| Contexte | École, 2023 · équipe : `[À COMPLÉTER PAR NLT]` |
| Mon rôle | `[À COMPLÉTER PAR NLT]` |
| Stack | Arduino · Tinkercad |

<table>
  <tr>
    <td width="50%"><img src="assets/parking-prototype-lcd.webp" alt="Prototype : l'écran LCD affiche que le parking est plein"></td>
    <td width="50%"><img src="assets/parking-schema-tinkercad.webp" alt="Schéma du montage dans Tinkercad"></td>
  </tr>
</table>

---

## English summary

Short school projects from EIGSI: a floor-disinfection mobile robot (Arduino C++, ultrasonic obstacle avoidance, non-blocking timed liquid injection, FreeCAD and ANSYS), a coupled electromagnetic-thermal COMSOL simulation for active infrared thermography defect detection, and an Arduino smart-parking counter with an LCD display. Team size and my exact role for each project are listed in each section.
