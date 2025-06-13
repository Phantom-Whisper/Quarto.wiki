# Description de l'architecture du code
Notre application **Quarto** est une application bureau exécutable sous Windows. Cette application est une version numérique du jeu de plateau du même nom et a pour but de suivre la dynamique de rendre plus accessible le jeu de réflexion après une version pour les déficients visuels.

Du côté développement de l'application, nous avons choisi de concevoir une application flexible pour pouvoir l'adapter à tous type d'OS ou bien par exemple de pouvoir réutiliser du code pour la transformer en application web.

Le modèle (projet Model dans la solution) contient les classes "logiques" qui servent de base pour construire l'application. Mais aussi l'implémentation des interfaces. 
Le manager (projet Manager dans la solution) contient les interfaces et leurs implémentations assurant le fonctionnement de base de l'application, pouvoir jouer une partie de Quarto.

Les pages sont contenues dans le projet QuartoApp et nous permettent de proposer une expérience utilisateur la plus agréable possible tout en contribuant à leur efficacité en tant que joueur. Grâce à l'utilisation de Views que nous avons crée, nous proposons des boutons customisés pour rester dans le thème général de l'application et des cartes pour retrouver les statistiques de chaque joueur. Il est possible dans les paramètres de changer le thème de l'application pour s'adapter aux préférences de chacun, mais aussi à différents niveaux de luminosité extérieure.

Pour pouvoir sauvegarder les scores des joueurs mais aussi leurs parties, nous avons décidé d'utiliser des fichiers XML car ces derniers sont plus adaptés à notre application et nous permettent d'ajouter plus simplement des données lors de nouvelles parties.

Enfin, notre application est jouable dans plusieurs langues (Français/Anglais pour le moment) pour augmenter le public visé. De plus, les joueurs auront la possibilité de continuer une partie non terminée ou de revoir une partie terminée.

# Diagramme de paquetage
Ce diagramme a pour but de montrer les différents projets présents dans notre solution. Nous pouvons voir plusieurs projets :
* `Model` : Contient les classes en C# servant de structure à notre application. Elles sont dans un projet à part pour faciliter leurs utilisations dans une application web par exemple.
* `Test` : Contient les tests concernant les classes présentent dans Model. Ils permettent à SonarQube de vérifier notre code mais aussi que les variables sont bien crées.
* `Manager` : Contient les classes permettant la gestion de nos classes provenant de Model. Cela permet de créer des groupes de plusieurs objets et de les gérer de manière optimisé.
* `ConsoleApp` : Ce projet nous permet de tester grâce au terminal si nos classes fonctionnent bien. Nous pouvons ainsi faire nos tests sans les intégrer directement dans notre projet QuartoApp qui est le projet graphique.
* `QuartoApp` : Ce projet est est donc la partie graphique qui met en liaison Model, Persistance et Manager. Il permet à tout utilisateur d'exploiter l'application de l'ouverture à sa fermeture. 
* `Persistance` : Ce projet permet de sauvegarder et de charger les données de jeu <span style="color: #a93226">(à implémenter)</span>.

```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black

@startuml
package Model {
}
package Manager {
}
package QuartoApp {
}

package Test {
}

package ConsoleApp {
}

Test ..> Model : <<use>>
Manager ..> Model : <<use>>
QuartoApp ..> Manager : <<use>>

ConsoleApp ..> Manager : <<use>>
@enduml
```
# Description des classes de l'application
## Projet Model
Ce projet est le cœur de l'application. Il contient tous les composants logiques nécessaires pour le fonctionnement de base du jeu. Nous avons choisi, pour simplifier la gestion des différentes fonctionnalités de l'application, que chaque classe implémentera une interface qui lui est dédiée (Ex: Bag implémente IBag). Cela permet une implémentation plus portable, structurée et sécurisée de notre `Model` avec `Manager tout en évitant une dépendance circulaire (`Manager` dépend de `Model` et `Model`dépend de `Manager`). Certaines classes sont aussi abstraites pour mieux définir leurs comportements par des classes filles.

### Classe Piece
Cette classe permet de gérer les pièces utilisées lors d'une partie de Quarto. Elle implémente les propriétés `IsSquare`, `IsFull`, `IsLight` et `IsBig` de l'interface `ÌPiece` qui sont des booléen due à la dualité des différentes caractéristiques, ne pouvant être que rond ou carré, plein ou creusé, clair ou foncé, grande ou petite. 
Cette implémentation nous est utile principalement dans les règles pour vérifier s'il y a un Quarto. Elle implémente aussi des méthodes de comparaison issues de `IEquatable` permettant de les comparer entre elles mais aussi avec d'autres objets. 



```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black
skinparam classFontName Tahoma

'------------------ PIECE ------------------

Class IPiece <<interfaces>> {
   - isSquare : boolean 
   - isLight : boolean 
   - isBig : boolean 
   - isFull : boolean 
   --
}

Class Piece {
   + isSquare : boolean 
   + isLight : boolean 
   + isBig : boolean 
   + isFull : boolean
   --
   + Piece(isSquare : boolean, isLight : boolean, isBig : boolean, isFull : boolean) 
   + ToString() : string
   + Equals(other : Piece) : boolean
   + Equals(other : object) : boolean
   + GetHashCode() : int
}


IPiece <|.. Piece

@enduml
```

### Classes Player, PlayerHumain et PlayerIA
Issues d'une classe abstraite `Player` qui implémente des méthodes de comparaison issues de `IEquatable` permettant de comparer deux joueurs mais aussi avec d'autres objets., les classes `PlayerHumain` et `PlayerIA` permettent de pouvoir jouer au jeu de manière efficace.
Nous avons choisi d'utiliser une classe abstraite pour faciliter l'implémentation des rôles d'un joueur et les actions qu'il peut faire. En effet, un joueur humain pourra augmenter son nombre de victoires alors qu'un joueur IA n'en a pas besoin. Mais aussi l'ajout d'autres sorte de joueurs. Nous avons aussi `PlayerIA` qui est abstraite pour permettre la mise en place future de meilleure IA car pour le moment il y a seulement `DumbIAPlayer` qui joue de manière aléatoire.

Ainsi les classes dérivant de Player ont la principal fonction de jouer un tour soit poser une pièce et choisir une pièce pour son adversaire.

```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black
skinparam classFontName Tahoma

@startuml
'------------------ PLAYER ------------------

Interface IPlayer <<interfaces>> {
   - Name : string
   --
   - PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
}

abstract Class Player <<abstract>>{
    + string Name
    --
    + Player( name : string)
    + {abstract} PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
    + Equals( p1 : Player, p2 : Player ) : boolean
    + GetHashCode( player : Player ) : int
}

Class HumanPlayer {
  + HumanPlayer(name : string) 
  + PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
}

abstract Class AIPlayer <<abstract>>{
    # PlayerIA(name : string)
}

Class DumbIAPlayer {
  + DumbIAPlayer(name : string) 
  + PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
}

IPlayer <|.. Player
Player <|.. HumanPlayer
Player <|.. AIPlayer
AIPlayer <|.. DumbIAPlayer

@enduml
```


### Classe Bag
Cette classe représente le sac contenant l'ensemble des pièces disponibles avant leur placement sur le plateau. Elle assure la gestion dynamique du stock de pièces tout au long de la partie.

Ainsi cette la classe `Bag` qui implémente l'interface `IBag` permet de : 
- mettre en place toute les pièces nécessaires
- savoir si le sac est vide 
- Ajouter une pièce au sac
- Prendre une pièce du sac et ainsi le supprimer de celui-ci

```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black
skinparam classFontName Tahoma

@startuml
'------------------ BAG ------------------

Interface IBag <<interfaces>> {
  - Baglist : IPiece *
  --
  - IsEmpty() : boolean
  - RemovePiece( piece : IPiece) :void
}

Class Bag{
  - Baglist : IPiece * 
  - pieces : IPiece *
  --
  + Bag()
  + IsEmpty() : boolean
  + AddPiece( piece : IPiece) : void
  + TakePiece(piece : IPiece) : IPiece
  + RemovePiece( piece : IPiece) :void
  - Init() : void
  + ToString() : string
}

IBag <|.. Bag

@enduml
```


### Classe Board
Cette classe représente le plateau de jeu et assure la gestion de son état tout au long d'une partie. Elle centralise les opérations liées à l'ajout, la consultation et la validation des pièces sur le plateau.

```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black
skinparam classFontName Tahoma

@startuml
'------------------ BOARD ------------------

Interface IBoard <<interfaces>> {
   - grid : Piece *
   - SizeX : int
   - SizeY : int
   --
   - IsBoardFull() : boolean
   - IsEmpty(row : int, col : int) : boolean
   - GetPiece(row : int, col :int) : IPiece
   - IsOnBoard(row : int, col :int) : boolean
   - PositionXPiece(piece : IPiece) : int
   - PositionYPiece(piece : IPiece) : int
   - PositionPiece(piece : IPiece) : (int row, int col) 
   - InsertPiece( piece : IPiece, row : int, col : int) : void
}


Class Board {
   - grid : Piece *
   +/ SizeX : int
   +/ SizeY : int
   +/ NbCells : int
   --
   + Board() 
   + Board(int x, int y) 
   + InsertPiece( piece : IPiece, row : int, col : int) : void
   + ToString() : string
   + IsEmpty(row : int, col : int) : boolean
   + GetPiece(row : int, col :int) : IPiece
   + IsOnBoard(row : int, col :int) : boolean
   + ClearBoard() : void
   + IsBoardFull() : boolean
   + PositionXPiece(piece : IPiece) : int
   + PositionYPiece(piece : IPiece) : int
   + PositionPiece(piece : IPiece) : (int row, int col) 
}


IBoard <|.. Board

@enduml
```
## Projet Manager
Ce projet a pour but de gérer les classes présentent dans le `Model` en respectant les contraintes imposées par les règles du jeu ainsi que de restreindre les actions que l'utilisateur peut réaliser. Contraindre la manière dont l'utilisateur peut interagir avec la logique de notre application nous permet de protéger notre modèle. Cette protection assure que les valeurs (ex: les pièces jouées sur le plateau ou le nombre de victoire d'un joueur) ne soient pas changées autrement que comme les règles de jeu ne le permettent. Elles sont mises dans un projet dédié pour assurer la maintenabilité du code, sa lisibilité par n'importe qui voulant travailler dessus. Mais aussi pour faciliter l'apport de nouveau code ajoutant des fonctionnalités comme de nouvelles règles, de nouvelles pièces ou une autre implémentation de la sauvegarde ainsi qu'une possible réutilisation dans d'autres projets.

### Interface IRules et ses implémentations
L'interface `IRules` définit le contrat de "base" que doivent respecter toutes les règles du jeu, quel que soit le niveau de complexité (débutant ou avancé). Ces méthodes sont celles que l'on juge nécessaire à toute implémentation de l'interface pour assurer une compatibilté optimale avec le reste du code déjà présent. Elle encapsule donc les comportements fondamentaux associés à la validation des coups et à la détection des conditions de victoire.

```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black
skinparam classFontName Tahoma

@startuml
'------------------ RULESMANAGER ------------------

Interface IRulesManager <<interfaces>> {
    --
    - IsGameOver(bag : IBag, IBoard : board) : boolean
    - IsQuarto(board : IBoard, pieces : Pieces*) : boolean
}

Class RulesBeginner {
    --
    + IsGameOver(bag : IBag, IBoard : board) : boolean
    + {static} IsMoveValid(board : Board, row : int, col : int) : boolean
    + {static} IsRow( board : Board, pieces : Pieces* ) : boolean
    + {static} IsColumn( board : Board, pieces : Pieces* ) : boolean
    + {static} IsDiagonal1( board : Board, pieces : Pieces* ) : boolean
    + {static} IsDiagonal2( board : Board, pieces : Pieces* ) : boolean
    + {static} IsSameShape(pieces : Piece*) : boolean
    + {static} IsSameColor(pieces : Piece*) : boolean
    + HasCommonAttribute(pieces : Piece*) : boolean
    + AreAligned( board : IBoard, pieces : Pieces) : boolean
    + IsQuarto(board : IBoard, pieces : Pieces*) : bool
    + {static} GetAvailablePositions( board : Board ) : (row : int ,col : int)*
    + PlayAMove( piece : IPiece,row : int , col : int , board : Board ) : boolean
}

Class Rules {
   --
   + {static} IsSameSize(pieces : Piece*) : boolean
    + {static} IsSameState(pieces : Piece*) : boolean
    + HasCommonAttribute(pieces : Piece*) : boolean
}

Class RulesAdvanced {
    --
   + {static} IsAround( board : Board, pieces : Pieces* ) : boolean
   + AreAligned( board : IBoard, pieces : Pieces) : boolean
}

IRulesManager <|.. RulesBeginner
RulesBeginner <|.. Rules
Rules <|.. RulesAdvanced
@enduml
```

### Interface IGameManager et ses implémentations
L'interface `IGameManager` définit les opérations essentielles pour contrôler le cycle de vie d'une partie. Elle formalise les actions nécessaires à l'initialisation, la sauvegarde, le chargement et la fin d'un jeu. Cette abstraction permet une séparation claire entre la logique de gestion de partie et les composants de l'interface utilisateur ou de la logique métier.

```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black
skinparam classFontName Tahoma

@startuml
'------------------ GAMEMANAGER ------------------
Interface IGameManager <<interfaces>>{
   --
   - OnAskPieceToPlay(args : AskPieceToPlayEventArgs)
   - GetAvailablePieces() : IPieces * 
   - RequestCoordinates( player : IPlayer ) : (row : int, col : int)
   - Run() : void
}

Class GameManager {
   - turnNumber : int
   - rules : IRulesManager
   - bag : IBag
   + CurrentPlayer : IPlayer *
   - currentPlayerIndex : int
   + GetAvailablePieces : IPiece *
   - pieceToPlay : IPiece
   --
   + Run() : void
   - RequestNewPiece() : void
   - FirstTurn() : void
   + Turn() : void
   + SwitchCurrentPlayer() : void
   + RequestCoordinates( player : IPlayer ) : (row : int, col : int)
   + Display() : void
   .. Evenement ..
   + OnDisplayMessage(message : string)
   - OnGameStarted(args : GameStartedEventArgs)
   - OnQuarto(args : QuartoEventArgs)
   - OnBoardChanged(args : BoardChangedEventArgs)
   - OnBagChanged(args : BagChangedEventArgs) 
   - OnAskPieceToPlay(args : AskPieceToPlayEventArgs)
   - OnGameEnd(args : GameEndEventArgs)
   - OnAskedCoordinate(args : AskCoordinatesEventArgs)
}

IGameManager <|.. GameManager

@enduml
```

## Justification logique de l'implémentation
La logique de l'implémentation de l'application tourne autour de la volonté de séparer clairement les responsabilités tout en permettant la réutilisation et l'extension des fonctionnalités de l'application **Quarto**.

Toutes les entités de base du jeu (`Player`, `Piece`, `Board`, `Bag`) sont stockées dans le projet `Model`, ce qui permet d'y accéder facilement depuis n'importe quelle autre partie de l'application. Chaque entité y est définie de manière autonome et orientée objet, ce qui simplifie la gestion des états pendant une partie. Le projet `Manager`, quant à lui, agit comme un intermédiaire entre les entités de base et les actions de l'utilisateur : il regroupe la logique métier et les règles du jeu. Ainsi, la page principale ou les vues graphiques n'ont pas à connaître les détails internes des règles, ce qui facilite leur maintenance et leur adaptation à d'autres interfaces (comme une application web ou mobile).

Les interfaces comme `IRules` ou `IGameManager` permettent de définir un contrat que toutes les règles ou gestionnaires de partie doivent respecter. Cela permet, par exemple, d'intégrer plusieurs niveaux de difficulté sans devoir modifier le cœur du moteur du jeu. Cette organisation permet aussi de centraliser et mutualiser les traitements (validation d'un coup, détection de victoire, etc.) tout en évitant la redondance du code.

La page principale de l'application (projet `QuartoApp`) s'appuie sur un système de vues personnalisées qui facilitent l'interaction : boutons thématiques, affichage dynamique des statistiques ou encore gestion du thème visuel et de la langue. Le choix de tout regrouper dans une interface XAML permet une mise en page flexible et un rendu accessible, avec des options d'accessibilité pensées pour tous les publics.

Chaque partie de jeu est sauvegardée via des fichiers XML, choisis pour leur lisibilité et leur souplesse d'extension. Cette solution permet de réutiliser facilement les données ou de les transférer d'une version de l'application à une autre. La couche de persistance est isolée dans un projet à part (`Persistance`) pour faciliter un éventuel remplacement par une base de données ou un autre système.

Enfin, les parties peuvent être reprises ou rejouées, et l'application est disponible en plusieurs langues. Ces choix visent à élargir le public visé tout en assurant une expérience utilisateur complète et cohérente, sans sacrifier la qualité du code ou sa maintenabilité.


# Diagramme de classes
Pour plus d'information veuillez vous référez à la [documentation](https://codefirst.iut.uca.fr/documentation/gabriel.coudel-koumba/doxygen/Quarto/html/)


```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #B4D8EE
skinparam classBorderColor #3B4D94
skinparam classArrowColor #3B4D94
skinparam classFontColor #black
skinparam classFontName Tahoma

@startuml

'================== CLASSES ==================
'------------------ PIECE ------------------

Class IPiece <<interfaces>> {
   - isSquare : boolean 
   - isLight : boolean 
   - isBig : boolean 
   - isFull : boolean 
   --
}

Class Piece {
   + isSquare : boolean 
   + isLight : boolean 
   + isBig : boolean 
   + isFull : boolean
   --
   + Piece(isSquare : boolean, isLight : boolean, isBig : boolean, isFull : boolean) 
   + ToString() : string
   + Equals(other : Piece) : boolean
   + Equals(other : object) : boolean
   + GetHashCode() : int
}


IPiece <|.. Piece


'------------------ PLAYER ------------------

Interface IPlayer <<interfaces>> {
   - Name : string
   --
   - PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
}

abstract Class Player <<abstract>>{
    + string Name
    --
    + Player( name : string)
    + {abstract} PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
    + Equals( p1 : Player, p2 : Player ) : boolean
    + GetHashCode( player : Player ) : int
}

Class HumanPlayer {
  + HumanPlayer(name : string) 
  + PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
}

abstract Class AIPlayer <<abstract>>{
    # PlayerIA(name : string)
}

Class DumbIAPlayer {
  + DumbIAPlayer(name : string) 
  + PlayTurn(board : IBoard, currentPiece : IPiece, gameManager : IGameManager) : IPiece
}

IPlayer <|.. Player
Player <|.. HumanPlayer
Player <|.. AIPlayer
AIPlayer <|.. DumbIAPlayer

Player --> Bag
Player --> Board

'------------------ BOARD ------------------

Interface IBoard <<interfaces>> {
   - SizeX : int
   - SizeY : int
   --
   - IsBoardFull() : boolean
   - IsEmpty(row : int, col : int) : boolean
   - GetPiece(row : int, col :int) : IPiece
   - IsOnBoard(row : int, col :int) : boolean
   - PositionXPiece(piece : IPiece) : int
   - PositionYPiece(piece : IPiece) : int
   - PositionPiece(piece : IPiece) : (int row, int col) 
   - InsertPiece( piece : IPiece, row : int, col : int) : void
}


Class Board {
   +/ SizeX : int
   +/ SizeY : int
   +/ NbCells : int
   --
   + Board() 
   + Board(int x, int y) 
   + InsertPiece( piece : IPiece, row : int, col : int) : void
   + ToString() : string
   + IsEmpty(row : int, col : int) : boolean
   + GetPiece(row : int, col :int) : IPiece
   + IsOnBoard(row : int, col :int) : boolean
   + ClearBoard() : void
   + IsBoardFull() : boolean
   + PositionXPiece(piece : IPiece) : int
   + PositionYPiece(piece : IPiece) : int
   + PositionPiece(piece : IPiece) : (int row, int col) 
}


IBoard <|.. Board

Board --> "- grid *" Piece
IBoard --> "- grid *" Piece

'------------------ BAG ------------------

Interface IBag <<interfaces>> {
  --
  - IsEmpty() : boolean
  - RemovePiece( piece : IPiece) :void
}

Class Bag{
  --
  + Bag()
  + IsEmpty() : boolean
  + AddPiece( piece : IPiece) : void
  + TakePiece(piece : IPiece) : IPiece
  + RemovePiece( piece : IPiece) :void
  - Init() : void
  + ToString() : string
}


IBag --> "- Baglist *" Piece 

Bag --> "- Baglist *" Piece 
Bag --> "-pieces *" Piece 

'------------------ RULESMANAGER ------------------

Interface IRulesManager <<interfaces>> {
    --
    - IsGameOver(bag : IBag, IBoard : board) : boolean
    - IsQuarto(board : IBoard, pieces : Pieces*) : boolean
}

Class RulesBeginner {
    --
    + IsGameOver(bag : IBag, IBoard : board) : boolean
    + {static} IsMoveValid(board : Board, row : int, col : int) : boolean
    + {static} IsRow( board : Board, pieces : Pieces* ) : boolean
    + {static} IsColumn( board : Board, pieces : Pieces* ) : boolean
    + {static} IsDiagonal1( board : Board, pieces : Pieces* ) : boolean
    + {static} IsDiagonal2( board : Board, pieces : Pieces* ) : boolean
    + {static} IsSameShape(pieces : Piece*) : boolean
    + {static} IsSameColor(pieces : Piece*) : boolean
    + HasCommonAttribute(pieces : Piece*) : boolean
    + AreAligned( board : IBoard, pieces : Pieces) : boolean
    + IsQuarto(board : IBoard, pieces : Pieces*) : bool
    + {static} GetAvailablePositions( board : Board ) : (row : int ,col : int)*
    + PlayAMove( piece : IPiece,row : int , col : int , board : Board ) : boolean
}

Class Rules {
   --
   + {static} IsSameSize(pieces : Piece*) : boolean
    + {static} IsSameState(pieces : Piece*) : boolean
    + HasCommonAttribute(pieces : Piece*) : boolean
}

Class RulesAdvanced {
    --
   + {static} IsAround( board : Board, pieces : Pieces* ) : boolean
   + AreAligned( board : IBoard, pieces : Pieces) : boolean
}

IRulesManager <|.. RulesBeginner
RulesBeginner <|.. Rules
Rules <|.. RulesAdvanced


'------------------ GAMEMANAGER ------------------
Interface IGameManager <<interfaces>>{
   --
   - OnAskPieceToPlay(args : AskPieceToPlayEventArgs)
   - GetAvailablePieces() : IPieces * 
   - RequestCoordinates( player : IPlayer ) : (row : int, col : int)
   - Run() : void
}

Class GameManager {
   - turnNumber : int
   - currentPlayerIndex : int
   --
   + Run() : void
   - RequestNewPiece() : void
   - FirstTurn() : void
   + Turn() : void
   + SwitchCurrentPlayer() : void
   + RequestCoordinates( player : IPlayer ) : (row : int, col : int)
   + Display() : void
   .. Evenement ..
   + OnDisplayMessage(message : string)
   - OnGameStarted(args : GameStartedEventArgs)
   - OnQuarto(args : QuartoEventArgs)
   - OnBoardChanged(args : BoardChangedEventArgs)
   - OnBagChanged(args : BagChangedEventArgs) 
   - OnAskPieceToPlay(args : AskPieceToPlayEventArgs)
   - OnGameEnd(args : GameEndEventArgs)
   - OnAskedCoordinate(args : AskCoordinatesEventArgs)
}

IGameManager <|.. GameManager

GameManager --> "- rules" IRulesManager 
GameManager --> "- bag" IBag 
GameManager --> "+ CurrentPlayer *" IPlayer

'------------------ SCOREMANAGER ------------------

Interface IScoreManager  <<interfaces>> {
   - AddVictory(winner : IPlayer)
   - SaveScore(filepath : string)
   - LoadScore(filepath : string)
   - GetScore(player : IPlayer) : int 
}

@enduml
```

# Diagramme de séquence 
```plantuml
@startuml
actor Players order 10
participant Program order 20
participant GameManager order 30
participant Rules order 40

== Initialization ==
activate Program
Program -> Players : Menu()
Players --> Program : int choice
alt 1

activate Program
Program -> Program : CreatePlayers(bool solo, IPlayers players)
Players --> Program : string name
deactivate Program

GameManager -> Program : GameStarted

== Loop of the game ==
activate GameManager
GameManager -> GameManager : SwitchCurentPlayer()
GameManager -> GameManager : RequestNewPiece()
GameManager -> GameManager : Remove piece to play
GameManager -> GameManager : SwitchCurentPlayer()

loop while IsGameOver() != True
	Rules -> GameManager : IsGameOver()
	GameManager --> GameManager : boolean
	GameManager -> Program : Display()

	alt currentPlayerIndex == 0
    	GameManager -> GameManager : turnNumber++
	end
	alt turnNumber >= 4 
    	Program -> Players : Quarto ?
    alt y
    	Program -> Rules : IsQuarto ?
        Rules --> Program : boolean
        alt True 
           GameManager -> Rules : IsGameOver = True

		else False
			alt pieceToPlay != null 
               GameManager -> GameManager : Remove piece to play
               GameManager -> GameManager : RequestNewPiece()
               GameManager -> GameManager : SwitchCurentPlayer()
			end
		end

	else n
		alt pieceToPlay != null 
           GameManager -> GameManager : Remove piece to play
           GameManager -> GameManager : RequestNewPiece()
           GameManager -> GameManager : SwitchCurentPlayer()

		end
	end
	end
    deactivate GameManager
end
deactivate Program


@enduml

```
