# TreeJoin


**Display Name:** Tree Join
**Category:** Dataflow
**Type:** SetTransformation

## Short Description
Tree join component for hierarchical data joining.

## Description
Tree join component that performs joins on hierarchical/tree-structured data with configurable node limits and sorting options. When configuring a Tree Join, follow these essential steps:
1. **Input Classification**: Always determine which input is the parent and which is the child
2. **Root Mapping**: Map the first input to the root of the resulting tree structure
3. **Child Integration**: Map the top node of the second input to the `<New Member>` node and set that member as a collection
These principles ensure proper hierarchical data organization and maintain the tree structure integrity during the join operation.

## Properties
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "TreeJoinActionState",
  "type": "object",
  "description": "Tree join component state configuration.",
  "additionalProperties": false,
  "properties": {
    "JoinInDatabase": {
      "type": "boolean",
      "description": "Tree join component state configuration."
    },
    "IsCaseSensitive": {
      "type": "boolean",
      "description": "Tree join component state configuration."
    },
    "SortLeftInput": {
      "type": "boolean",
      "description": "Tree join component state configuration."
    },
    "SortRightInput": {
      "type": "boolean",
      "description": "Tree join component state configuration."
    },
    "MaxResultNodeCount": {
      "type": "integer",
      "description": "Tree join component state configuration.",
      "format": "int32"
    },
    "MaxChildCount": {
      "type": "integer",
      "description": "Tree join component state configuration.",
      "format": "int32"
    },
    "IsResolved": {
      "type": "boolean",
      "description": "Tree join component state configuration."
    },
    "JoinKeys": {
      "type": [
        "array",
        "null"
      ],
      "description": "Tree join component state configuration.",
      "items": {
        "$ref": "#/definitions/JoinKey"
      }
    }
  },
  "definitions": {
    "JoinKey": {
      "type": "object",
      "description": "Tree join component state configuration.",
      "additionalProperties": false,
      "properties": {
        "LeftKey": {
          "type": [
            "null",
            "string"
          ],
          "description": "Tree join component state configuration."
        },
        "RightKey": {
          "type": [
            "null",
            "string"
          ],
          "description": "Tree join component state configuration."
        }
      }
    }
  }
}
```

