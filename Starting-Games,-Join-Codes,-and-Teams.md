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
  "joinMode" : "uniqueCodes" //This option is necessary but doesn't do anything interesting (yet!)
}
```
## Join Codes 
After you create a game, the server will respond with some game information including **the Join Codes**.

**Godot Plugin** - Connect to the *game_started* signal. When you successfully start a game, this signal will include the join codes.
```gdscript
func _ready() -> void:
	ScryMirror.game_started.connect(_my_function)

func _my_function(joinCodes:Array):
	print(joinCodes) 
	# Something like ["W5PCPB","W5PCPB-KM8"] will be on the console
```