GameGlyph is an exploration on abstracting the ability to describe the game components and business logic using either natural language or a hybrid parametrized language. In an attempt to keep the scope small, the exploration starts with board games that have a reduced rule set like Tic-Tac-Toe, Uno, Monopoly.

Although the parametrization will make it somewhat dependent on the parser, the idea is to evolve it to as close as natural language as possible.

The end vision of the DSL is to have a toolset where game designers can easily and quickly (in a matter of hours) prototype a game idea in as many platforms as needed.

Initial planned toolset:
* Code translators for the Unity, Epic Unreal and a hand tailored platform.
* Visual interface tools to easily drag and drop components and create the games.
* DSL to describe game components and logic.