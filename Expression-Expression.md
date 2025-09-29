# Expression


**Display Name:** Expression
**Category:** Dataflow
**Type:** SingleTransformation

## Short Description
Flow template: Expression

## Description
Flow template: Expression

## Properties
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "ExpressionActionState",
  "definitions": {
    "BaseLayoutActionState": {
      "allOf": [
        {
          "$ref": "#/definitions/BaseActionState"
        },
        {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "Fields": {
              "type": [
                "array",
                "null"
              ],
              "items": {
                "$ref": "#/definitions/BaseFieldState"
              }
            }
          }
        }
      ]
    },
    "BaseFieldState": {
      "type": "object",
      "description": "DTO representing an aggregate field in the Aggregate action state.",
      "additionalProperties": false,
      "properties": {
        "Name": {
          "type": [
            "null",
            "string"
          ],
          "description": "DTO representing an aggregate field in the Aggregate action state."
        },
        "DataType": {
          "description": "DTO representing an aggregate field in the Aggregate action state.",
          "oneOf": [
            {
              "$ref": "#/definitions/DataType"
            }
          ]
        },
        "ExpressionText": {
          "type": [
            "null",
            "string"
          ],
          "description": "DTO representing an aggregate field in the Aggregate action state."
        },
        "Description": {
          "type": [
            "null",
            "string"
          ],
          "description": "DTO representing an aggregate field in the Aggregate action state."
        }
      }
    },
    "DataType": {
      "type": "integer",
      "description": "DTO representing an aggregate field in the Aggregate action state.",
      "x-enumNames": [
        "Unknown",
        "Integer",
        "Real",
        "String",
        "Boolean",
        "Date",
        "TimeStamp",
        "Null",
        "Image",
        "ByteArray",
        "Base64",
        "Any",
        "DbInfo",
        "WebInfo",
        "Guid",
        "TimeSpan",
        "Decimal",
        "Stream",
        "FtpInfo",
        "RestApiInfo",
        "DateTimeWithOffset",
        "AS2Info",
        "Geography",
        "Geometry",
        "Vector",
        "BVector",
        "SVector",
        "TsVector",
        "Dictionary",
        "Template",
        "AiDataResult"
      ],
      "enum": [
        0,
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10,
        11,
        12,
        13,
        14,
        15,
        16,
        17,
        18,
        19,
        20,
        21,
        22,
        23,
        24,
        25,
        26,
        27,
        28,
        29,
        30
      ]
    },
    "BaseActionState": {
      "type": "object",
      "additionalProperties": false
    }
  },
  "allOf": [
    {
      "$ref": "#/definitions/BaseLayoutActionState"
    },
    {
      "type": "object",
      "description": "DTO representing an aggregate field in the Aggregate action state.",
      "additionalProperties": false,
      "properties": {
        "UseExpressionGenerator": {
          "type": "boolean",
          "description": "DTO representing an aggregate field in the Aggregate action state."
        }
      }
    }
  ]
}
```

