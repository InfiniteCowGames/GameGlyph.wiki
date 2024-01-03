## Natural Language exploration

```
{
  "Game": "Tic-Tac-Toe",
  "Metadata": {
    "BoardType": "Grid",
    "BoardSize": "3x3",
    "PlayerCount": 2,
    "PlayerSymbols": ["X", "O"],
    "TurnMechanism": "Alternating",
    "WinningSequenceLength": 3
  },
  "Rules": {
    "Move": "Place a symbol in an empty cell",
    "WinCondition": "Align 3 same symbols in a row, column, or diagonal",
    "DrawCondition": "Board is full with no winner"
  }
}
```

```
{
  "Game": "Kingdomino",
  "Metadata": {
    "BoardType": "Grid",
    "BoardSize": "5x5 per player",
    "PlayerCount": "2 to 4",
    "TurnMechanism": "Variable based on tile selection",
    "TileTypes": ["Wheat", "Forest", "Water", "Grassland", "Swamp", "Mine"],
    "TileAttributes": ["Terrain Type", "Crown Count"],
    "ScoringMechanism": "Based on contiguous terrain and crowns"
  },
  "Rules": {
    "Setup": "Each player starts with a 1x1 castle tile",
    "DraftingMechanism": "Players draft and place tiles adjacent to their kingdom",
    "TilePlacement": "At least one terrain type must match adjacent tiles",
    "EndCondition": "Game ends after 12 rounds (when no tiles are left)",
    "Scoring": "Calculate score based on contiguous terrain size times crowns"
  }
}

```

## Parametrized Exploration

```
{
    "Game": "Kingdomino",
    "Components": {
        "Tiles": [
            {
                "Name": "Castle",
                "Attributes": [
                    "StartPoint"
                ]
            },
            {
                "Name": "Terrain",
                "Types": [
                    "Wheat",
                    "Forest",
                    "Water",
                    "Grassland",
                    "Swamp",
                    "Mine"
                ],
                "Attributes": [
                    "Crown"
                ]
            }
        ]
    },
    "Players": {
        "min": "2",
        "max": "4",
        "StartingPiece": "Castle"
    },
    "Rules": {
        "Setup": {
            "Action": "Distribute",
            "Object": "Castle",
            "ForEach": "Player"
        },
        "TileDrafting": {
            "Method": "Sequential",
            "Action": "PickTile"
        },
        "TilePlacement": {
            "AdjacentTo": [
                "Castle"
            ],
            "TerrainMatchRequired": true
        }
    },
    "Scoring": {
        "BasedOn": "ConnectedTerrains",
        "Multiplier": {
            "Piece": "Crown",
            "ValuePerPiece": 1
        }
    },
    "EndConditions": {
        "RoundsComplete": {
            "Number": 12
        }
    }
}
```

```
{
    "Game": "Tic-Tac-Toe",
    "Components": {
        "Board": {
            "Type": "Grid",
            "Size": "3x3"
        },
        "Symbols": [
            "X",
            "O"
        ]
    },
    "Players": {
        "Count": 2,
        "Symbols": [
            "X",
            "O"
        ]
    },
    "Rules": {
        "Setup": {
            "Action": "Initialize",
            "Board": "Empty"
        },
        "TurnOrder": "Alternating",
        "Move": {
            "PlaceSymbol": {
                "Condition": "EmptyCell",
                "ChangeBoardState": true
            }
        }
    },
    "WinConditions": {
        "LineCompletion": {
            "Length": 3
        }
    },
    "EndConditions": {
        "BoardFull": {
            "Result": "Draw"
        }
    }
}

```