Game objects will be serialized as JSON.

A saved game file will be in the following format
```JSON
{
     "dimensions":{
           "width":2000,
           "length":3000
     },
     "humanplayer":{
         "xcoord":123.45,
         "ycoord":2345.6
      },
      "gravitywells":[
           {
                "xcoord":135.7,
                "ycoord":246.8,
                "currentcolor":"red"
           }
      ],
      "orbs":[
            {
                "xcoord":135.7,
                "ycoord":246.8,
                "currentcolor":"red"
           }
      ]
}
```
      