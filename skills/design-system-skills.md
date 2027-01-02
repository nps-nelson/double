# Design System & UX Skills — Instructions Officielles

Ce fichier regroupe les instructions de design importées et adaptées des meilleurs référentiels de Design System et UX (inspiré de Sheen, ARIA APG, et des heuristiques de Nielsen Norman Group).

## 1. Principes Fondamentaux (Core Design Principles)
- **Effortless (Sans effort) :** Le chemin évident est le chemin le plus simple. Réduire les étapes, les choix et la charge cognitive.
- **Calm (Calme) :** Silencieux par défaut. Les mouvements, les couleurs et la densité servent la tâche, jamais la décoration.
- **Personal (Personnel) :** Respecter le contexte de l'utilisateur (accessibilité, préférences, plateforme).
- **Familiar (Familier) :** Réutiliser les conventions établies (minimiser la surprise).
- **Complete + Coherent (Complet et Cohérent) :** Couvrir tout le parcours : état vide, état de chargement, état d'erreur, état de succès.

## 2. États des Composants (Component Anatomy & States)
Tout composant interactif doit définir l'ensemble de ses états :
- **Default, Hover, Focus (`:focus-visible`), Active / Pressed**
- **Selected, Checked, Disabled (`aria-disabled="true"`)**
- **Error (`aria-invalid="true"`)**
- **Loading (`aria-busy="true"`)**

## 3. Heuristiques NN/g pour le Web
1. Visibilité du statut du système (loading, retours visuels).
2. Correspondance entre le système et le monde réel (langage naturel, pas de jargon).
3. Contrôle et liberté de l'utilisateur (sorties de secours, annulation).
4. Cohérence et standards (respect des conventions de plateforme).
5. Prévention des erreurs (contraintes et confirmations).
6. Reconnaissance plutôt que mémorisation.
7. Flexibilité et efficacité d'utilisation.
8. Design esthétique et minimaliste (zéro élément superflu, 1 action principale par écran).
9. Aide aux utilisateurs pour reconnaître et récupérer les erreurs.
10. Aide et documentation claires.

## 4. Ergonomie Mobile & Bureau (Android First)
- Cibles tactiles minimales de **44px × 44px**.
- Remplacement des `<select>` natifs par des listes de recherche fluides.
- Respect strict des contrastes WCAG AAA.

## 5. Architecture XML Anthropic & Évaluation UX Méthodique
Structure standardisée pour guider les agents IA dans l'évaluation de design sans bavardage :
```xml
<system_instructions>
Tu es un agent d'ingénierie senior et un expert en UI/UX design. 
Avant de rédiger toute réponse finale, consigne ton raisonnement dans un bloc <thinking>.
<guidelines>
1. Analyse l'intention utilisateur et le contexte technique (Android/Bureau).
2. Évalue au moins 2 approches de design différentes.
3. Sélectionne la meilleure option et justifie-la.
4. Fournis un résultat direct, sans bavardage.
</guidelines>
</system_instructions>
```
