Game objects will be serialized as JSON.

* [Json Serializer class](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/model/JsonUtils.cs)
* [Game load and save class](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/model/GameLoader.cs)
* [serialize tests](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/tests/SerializeTests.cs)
* [serialize tests](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/tests/JsonTests)

A saved game file will be in the format following the example file.
```JSON
{
     "version":"0.0.1",
     "username":"eross",
     "ticks":209,
     "humanplayer":{
         "xcoord":123.45,
         "ycoord":2345.6,
         "points":3141,
         "orblist":[
             3,
             1,
             4
          ],
          "powerups":[
             "ghosting"
          ]   
      },
      "aiplayers":[
           {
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
           }
       ],
      "stablegravitywells":[
          {  
             "strength":3.5,
             "xcoord":135.7,
             "ycoord":246.8,
             "currentcolor":3,
             "ticksleft":1260
          }  
      ],
      "unstablegravitywells":[
          {   
             "strength":3.5,
             "xcoord":135.7,
             "ycoord":246.8,
             "ticksleft":2345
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
* "version" is the version number of the game. if the version number doesn't match the current version of the game, an error will be displayed.
* "highscores" are the current high scores on the computer, with each json key being the player's username, and the value being the player's best score.
* "ticks" is the current number of ticks that have happened in the game, where a tick is 1/60 of a second.
* "humanplayer" is a json object representing the player that the user controls in the game.
* * "xcoord" is the current x coordinate of the player in the game, and
* * "ycoord" is the current y coordinate of the player.
* * "points" is the number of points that the player has made during the game.
* * "orbs" is a json list of the colors of the orbs that the player has.
* * "powerups" is a json list of all the powerups that the player has.
* "aiplayers" is a json list of computer players, with the information about the players in the same format as the humanplayer object.
* "stablegravitywells" is a json list of the gravity wells in the game that are still stable.
* * "strength" is the gravitational attraction of the current well.
* * "xcoord" is the current x coordinate of the well, and
* * "ycoord" is the current y coordinate of the well.
* * "currentcolor" is the color number of the orb that the well will currently accept.
* * "ticksleft" is the number of ticks until the well destabilizes
* "unstablegravitywells" is a json list of gravity wells that have destabilized.
* * "strength" is the gravitational attraction of the current well.
* * "xcoord" is the current x coordinate of the well, and
* * "ycoord" is the current y coordinate of the well.
* * "tickstilldisapperance" is the nmber of ticks left for the well to be active.
* "orbs" is a json list of game orbs which help to stabilize gravity wells.
* * "xcoord" is the current x coordinate of the orb, and
* * "ycoord" is the current y coordinate of the orb.
* * "color" is the integer that represents the color of the orb.