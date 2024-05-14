# GameGlyph JSON DSL Documentation

## Table of Contents
1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [DSL Structure](#dsl-structure)
   - [Game Configuration](#game-configuration)
   - [Player Settings](#player-settings)
   - [Actions](#actions)
   - [Components](#components)
   - [Board Configuration](#board-configuration)
   - [Game Rules](#game-rules)
   - [Game Setup](#game-setup)
4. [Example Usage](#example-usage)
   - [Simple Game Example](#simple-game-example)
   - [Advanced Game Example](#advanced-game-example)
5. [Best Practices](#best-practices)
6. [Versioning and Changelog](#versioning-and-changelog)
7. [FAQ](#faq)
8. [Troubleshooting](#troubleshooting)
9. [Feedback and Contributions](#feedback-and-contributions)

## Introduction

The purpose of GameGlyph is to provide a programming language and platform agnostic way of describing a game. Because games can be extremely complex, GameGlyph is starting with simple turn-based board games. The intended audience are game developers in general but an emphasis has been made to make it easy for game designers as well. The applications of GameGlyph is to automatically generate the necessary project/code in different platforms with the given game definition. Initial supported platforms will be Unity, Typescript and the Infinite Cow Games platform (since this is my initial pipeline to produce games).

## Getting Started
Get comfortable with a tool that has JSON highlighting and auto-formatting. I recommend visual studio code since its very lightweight and has JSON formatting and validating out-of-the-box.

## DSL Structure

GameGlyph uses JSON as the organizational structure.

### Game Configuration
#### Name
A string that describes the name for the game, this will be used throughout the code to reference the game. Does not have any special syntax or semantics.

#### Players
A map type that describes the player configuration.

| Name     | Description|
| -------- | ------- |
| min      | Single value describing the required minimum amount of players to play the game. The game will not start if the platform has lobby support and this value is not met. |
| max      | Single integer value describing the maximum number of players the game supports |
| features | Array like property. High level, this installs features for the player object. Supports the values "name", "score", "hand" |


##### Player features

| Name     | Description|
| -------- | ------- |
| name     | Allows the player object to have a name. This will be used as the display for the player and allows the player to pick a name in platforms that support it. |
| score    | Allows the player to have a score. This is used by the "Scoring" section of the JSON |
| hand     | Allows the player to have storage that can be referenced by the "From" and "To" keywords in the "Action" structure. |

### Actions

#### Setup actions
* "CreateDrawPile", "Distribute", "RunOnce".

#### Turn actions
*  "DrawAndDisplay", "SelectPiece", "PlacePiece"

### Components

#### Board

Signals the game that a board will be used. This section configures it.

##### Board Configuration

| Name     | Description|
| -------- | ------- |
| width | Single string value describing how many columns does the board have |
| height | Single string value describing how many rows does the board have  |
| gridType | Can be "Squares" or "Hexagonal" |

#### Pieces
An array of valid piece types. These are meant to represent the visual components in the game, they usually have interactable features between the player and the game.

Supported types

| Name     | Description|
| -------- | ------- |
| StartPiece | Describes a piece the player is allowed to have from the start of the game. Allows setup actions to interact with this piece. |
| Domino     | A rectangular piece composed of 2 connected squares. Each square can have it's own set of properties  |

StartPiece properties

| Name     | Description|
| -------- | ------- |
| name     | Can be used as an identifier by actions. |
| color    | Visual color override. Default is white  |
| backgroundImg | The background image name that will be used when displaying this piece  |
| shape    | The shape that this piece will have. Default is Sprite  |


Domino properties

| Name     | Description|
| -------- | ------- |
| left | Map like structure that has properties. |
| right | Map like structure that has properties. |

Domino->left & right properties

| Name     | Description|
| -------- | ------- |
| Terrain | Can reference any structure of Type "Terrain". The value has to match the "Name" of the terrain. |
| Attributes | Map like structure that can be used to store arbitrary data to be used by Actions or Scoring multiplier sub-sections |



### Game Rules

#### PlayerTurnSequence
A key-value pair configuration that allows configuring the turn sequence for the game.

| Name     | Description|
| -------- | ------- |
| Sequence | Single string value. One of "singleTurnAtATime", "simultaneousTurns" |
| BeforeTurn | |
| Turn | |
| AfterTurn | |

#### Metadata
Sub-section of the "Rules" key that allows configuring objects that can be used by all the different rules sub-sections.

Supported sub-sections

| Name         | Description |
| --------     | -------     |
| Components   | Map like structure that accepts "type", "name" and "backgroundImg" |
| Turn actions | Map like structure that accepts "id", "action", "from", "amount", "visibleTo"  |

#### Gameplay
#### EndCondition
#### Scoring
#### Setup

Discuss the rules section, explaining turn sequences, actions, end conditions, and scoring.
### Game Setup
Describe the setup actions and how to initialize a game using the DSL.

## Example Usage
### Simple Game Example

```
{
    "Game": "Magical Realms",
    "Components": {
        "Interactables": [
            {
                "Id": "Terrain",
                "Types": [
                    "CelestialGrassland",
                    "EnchantedForest",
                    "MysticMountains",
                    "ArcaneDesert",
                    "ShadowyLands",
                    "ElementalOcean"
                ]
            },
            {
                "Id": "Spells",
                "Types": [
                    "CelestialGrassland",
                    "EnchantedForest",
                    "MysticMountains",
                    "ArcaneDesert",
                    "ShadowyLands",
                    "ElementalOcean"
                ]
            }
        ]
    },
    "Players": {
        "min": 2,
        "max": 4,
        "features": [
            "name",
            "hand"
        ]
    },
    "PlayerTurnSequence": {
        "Sequence": "progressive",
        "AvailableActionPointsPerTurn": 1
    },
    "PlayerActions": [],
    "Board": {
        "width": 6,
        "height": 6,
        "gridType": "squares"
    },
    "Rules": {
        "Actions": [
            {
                "id": "DrawTile",
                "Action": "Draw",
                "From": "TileDeck",
                "To": "Hand",
                "ActionPointsConsumed": 1
            },
            {
                "id": "DrawSpell",
                "Action": "Draw",
                "From": "SpellDeck",
                "To": "SpellsFound",
                "ActionPointsConsumed": 1
            },
            {
                "id": "Put",
                "Action": "Put",
                "From": "Hand",
                "To": "Board",
                "Validate": "IdMatch",
                "ActionPointsConsumed": 1
            }
        ],
        "Setup": [
            {
                "id": "DistributeTiles",
                "Action": "Distribute",
                "Object": "Tiles",
                "From": "TileDeck",
                "To": "Hand",
                "Count": 2,
                "ForEach": "Player",
                "Order": 3
            },
            {
                "id": "TileDeck",
                "Action": "CreatePile",
                "Type": "Terrain",
                "Distribution": {
                    "AllEqual": 7
                },
                "Order": 1
            },
            {
                "id": "SpellsFound",
                "Action": "CreateGoalList",
                "Type": "Spells",
                "Distribution": {
                    "AllEqual": 1
                },
                "Order": 1
            },
            {
                "id": "SpellPile",
                "Action": "CreatePile",
                "Type": "Spells",
                "Distribution": {
                    "AllEqual": 6
                },
                "Order": 2
            },
            {
                "id": "InitialTileDistribution",
                "Action": "RunOnce",
                "Run": {
                    "Action": "Distribute",
                    "Object": "Tiles",
                    "From": "TileDeck",
                    "To": "Board",
                    "Distribution": {
                        "Random": true,
                        "Repeat": 5
                    }
                },
                "Order": 4
            },
            {
                "id": "PickStartingPlayer",
                "Action": "PickStartingPlayer",
                "Method": {
                    "Dice": {
                        "min": 1,
                        "max": 20
                    }
                }
            }
        ]
    },
    "Scoring": {
        "BasedOn": "SimpleCount",
        "From": "SpellsFound"
    },
    "EndConditions": {
        "AnyPlayerCompletesAllGoals": {
            "From": "SpellsFound"
        }
    }
}
```

### Advanced Game Example
Provide a more complex example to demonstrate advanced features of the DSL.

## Best Practices
Share best practices for using the DSL efficiently, including tips on optimizing game design and avoiding common pitfalls.

## Versioning and Changelog
Document the versioning strategy and maintain a changelog for tracking changes and updates to the DSL.

## FAQ
Answer frequently asked questions about the DSL, its usage, limitations, and troubleshooting.

## Troubleshooting
Provide a guide for common issues users might encounter and how to resolve them.

## Feedback and Contributions
Explain how users can provide feedback or contribute to the DSL, including guidelines for contributions and contact information.

---

Remember to update the documentation regularly as the DSL evolves. Good documentation is key to user adoption and effective use of your DSL.
