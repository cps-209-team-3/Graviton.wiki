Game objects will be serialized as JSON.

A saved game file will be in the following format
```JSON
{
     "ticks":209,
     "dimensions":{
           "width":2000,
           "length":3000
     },
     "humanplayer":{
         "xcoord":123.45,
         "ycoord":2345.6,
         "points":3141,
         "orbs":[
             3,
             1,
             4
          ],
          "powerups":[
             "ghosting"
          ]   
      },        
      "gravitywells":[
          {   
             "xcoord":135.7,
             "ycoord":246.8,
             "currentcolor":3,
             "timetilldestabilization":12.6
          }  
      ],     
      "orbs":[
          {  
             "xcoord":135.7,
             "ycoord":246.8,
             "color":3
           }
      ]
}
```
      