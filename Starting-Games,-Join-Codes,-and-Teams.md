## Starting Games
Before you can do anything else, you'll need to start a game. Only one game can be running at a time per admin.

Here's how you'd start a game with **two** teams. You can set that 2 to a 0 for no teams (general audience only), or however many teams you need.

**Godot Plugin** - Run
```gdscript
ScryMirror.start_game(2)
```
**API** - HTTP POST 
```json
{
  "creatorName": "yourName",
  "key": 12345,
  "command": "startGame",
  "teamCount" : 2,
  "joinMode" : "uniqueCodes" //This option is necessary but doesn't do anything interesting (yet!). Leave it as-is for now.
}
```
## Join Codes 
After you create a game, the server will respond with some game information including **the join codes**.

**Godot Plugin** - Connect to 