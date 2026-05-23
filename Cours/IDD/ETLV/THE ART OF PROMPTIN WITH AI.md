[[ETLV]]
SLIDE 1:
peut importe les LLM's elles sont intelligentes mais sont de base aveugle sur les projet a moins d'activer la mémoire 
![[fonctionnement prompt.canvas]]
SLIDE 2
toute les LLM's on un seule langue native d'anglais pour réfléchir etc...

SLIDE 3
pour avoir les meilleur résultat il faut suivre une hiérarchie d'info
- [R_]RÔLE: qui ou quel métier fait la LLM 
- [T_]TACHE: que doit faire la LLM 
- [C_]CONTEXTE: donner les information importantes (image, photo, données)
- [F_] Format et contrainte: a quoi doit ressembler le texte et anticiper les erreurs probable

SLIDE 4:
forcer la LLM a avoir une certaine personnalité (dégrée) pour avoir un vocabulaire et des idée au même niveau

SLIDE 5
éviter d’être vague dans les demandes comme "aide moi" il faut plutôt utiliser des verbe de modalité comme fait le etc...

SLIDE 6
préciser le style d'action par des formatage 
par exemple le markdown, des morceau de code etc
demander aussi des limites précise comme ne pas ajouter des libraires supplémentaire ou certaine libraire ou alors qu'il doit démarrer en 15 ms etc

SLIDE 7
il vaut mieux prendre le temps d'écrire pour avoir le meilleur résultat possible et éviter les demande vague

SLIDE 8
les LLM's de maintenant sépare les instruction en deux "LAYER" différent 
prompt System :
- donner des info nécessaire et des donné importante du contexte générale
prompt utilisateur :
- donné précise sur le moment de ce que je veut 

CHALLENGE 
crée un jeu rétro connu en un seul prompt 
Idée:
- développeur rétro, professionnel avec 30 ans  d'expérience
- pacman
- leaderboar
- en HTML, CSS, JAVASCRIPT
- avec 3 ou quatre niveau avec la même structure 
- avec quatre Phantom (un rouge, un bleu, un orange et un rose)
- il faut que il y ai des petit animation pour les Phantom et pacman 
- ajouter la mécanique des fruit donnant des bonus de point (libre choix sur les fruits)

Version LLM :
Create a complete retro-style PAC-MAN game as if developed by a veteran arcade game programmer with 30 years of experience in the video game industry.

Requirements:

- Recreate the authentic PAC-MAN arcade gameplay experience.
- Use only HTML, CSS, and vanilla JavaScript.
- The game must run entirely in the browser without external frameworks or libraries.
- Produce clean, modular, and well-commented code.

Core Features:

- Fully playable PAC-MAN gameplay.
- Smooth movement and collision detection.
- Pellet and power-pellet mechanics.
- Score system.
- Lives system.
- Game over and restart system.

Ghost AI:

- Implement the behavior logic of all 4 ghosts inspired by the original PAC-MAN:
    - Blinky (aggressive chase behavior)
    - Pinky (ambush targeting)
    - Inky (unpredictable/vector-based movement)
    - Clyde (random/scatter hybrid behavior)
- Include:
    - Chase mode
    - Scatter mode
    - Frightened mode
    - Respawn behavior after being eaten

Levels:

- Create 3 to 4 progressively harder levels.
- Keep the same maze layout for all levels.
- Increase difficulty by:
    - Faster ghost speed
    - Reduced frightened duration
    - Smarter aggression timing
- Add classic arcade progression pacing.

Bonuses:

- Add bonus fruits/items appearing during gameplay.
- Different bonus items should grant different amounts of points.
- Include retro visual and sound feedback for bonuses.

Leaderboard:

- Create a persistent leaderboard storing all previous high scores.
- Use localStorage to save scores permanently in the browser.
- Allow players to enter their name after a game over.
- Display top scores in a retro arcade leaderboard screen.

Visual & Audio Style:

- Retro 1980s arcade aesthetic.
- Pixel-style visuals.
- Neon arcade color palette.
- CRT/scanline effect optional.
- Add retro sound effects using JavaScript audio.

Technical Expectations:

- Use object-oriented or modular JavaScript architecture.
- Separate game logic, rendering, AI, collision handling, and UI systems.
- Optimize movement and pathfinding.
- Maintain smooth performance at 60 FPS.

Deliverables:

- index.html
- style.css
- script.js
