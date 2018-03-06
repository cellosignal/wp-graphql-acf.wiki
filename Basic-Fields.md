All ACF basic fields are supported.

Field names used: Basic String, Basic Email, Basic Range, Basic Number, Basic Password, Basic Text Area, Basic Number.

```
query {
  posts {
    edges {
      node {
        basicStringField {
          value
        }
        basicEmailField {
  				value
        }
        basicRangeField {
          value
        }
        basicPasswordField {
          value
        }
        basicTextAreaField {
          value
        }
        basicNumberField {
          value
        }
      }
    }
  }
}
```
will return 

```
{
  "data": {
    "posts": {
      "edges": [
        {
          "node": {
            "basicStringField": {
              "value": "Testing string"
            },
            "basicEmailField": {
              "value": "name@email.com"
            },
            "basicRangeField": {
              "value": "55"
            },
            "basicPasswordField": {
              "value": "testing"
            },
            "basicTextAreaField": {
              "value": "This is the text area"
            },
            "basicNumberField": {
              "value": "10"
            }
          }
        }
      ]
    }
  }
}
```