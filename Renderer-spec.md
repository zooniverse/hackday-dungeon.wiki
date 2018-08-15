An up to date list of events can always be found in https://github.com/zooniverse/hackday-dungeon/blob/master/engine/src/robommo/events.cr in the bodies of the `as_json` methods.

### Sample

```json
{
  "rounds":[
    {
      "initial_world":{"width":10,"height":10,"entities":{}},
      "number":0,
      "events": [
        {"type":"spawn","entity":"fd48a2c9-00b6-4770-9712-020daf70856d","at":{"x":2,"y":2}},
        {"type":"spawn","entity":"322ba281-5540-44c7-b0a1-97726386084b","at":{"x":2,"y":2}},
        {"type":"spawn","entity":"0fda6fe8-38d3-4576-b8a3-d83fb2700896","at":{"x":2,"y":2}}
      ]
    },
    {
      "initial_world":{"width":10,"height":10,"entities":{"fd48a2c9-00b6-4770-9712-020daf70856d":{"id":"fd48a2c9-00b6-4770-9712-020daf70856d","coord":{"x":2,"y":2},"state":{"health":100,"ducked":false}},"322ba281-5540-44c7-b0a1-97726386084b":{"id":"322ba281-5540-44c7-b0a1-97726386084b","coord":{"x":2,"y":2},"state":{"health":100,"ducked":false}},"0fda6fe8-38d3-4576-b8a3-d83fb2700896":{"id":"0fda6fe8-38d3-4576-b8a3-d83fb2700896","coord":{"x":2,"y":2},"state":{"health":100,"ducked":false}}}},
      "number":1,
      "events":[
        {"type":"move","entity":"0fda6fe8-38d3-4576-b8a3-d83fb2700896","from":{"x":2,"y":2},"to":{"x":2,"y":1}}
      ]
    },
    {
      "initial_world":{"width":10,"height":10,"entities":{"fd48a2c9-00b6-4770-9712-020daf70856d":{"id":"fd48a2c9-00b6-4770-9712-020daf70856d","coord":{"x":2,"y":2},"state":{"health":100,"ducked":false}},"322ba281-5540-44c7-b0a1-97726386084b":{"id":"322ba281-5540-44c7-b0a1-97726386084b","coord":{"x":2,"y":2},"state":{"health":100,"ducked":false}},"0fda6fe8-38d3-4576-b8a3-d83fb2700896":{"id":"0fda6fe8-38d3-4576-b8a3-d83fb2700896","coord":{"x":2,"y":2},"state":{"health":100,"ducked":false}}}},
      "number":2,
      "events":[
        {"type":"ranged","entity":"0fda6fe8-38d3-4576-b8a3-d83fb2700896","coords":[],"hits":[]}
      ]
    }
  ]
}
```