# Server

|Type|Parameters|
|----|----------|
|connection|socket|
|disconnect||
|new player|reqform|
|movement|movement|
|msgClick|msgr|
|login|reqform|
|register|reqform|
|_|_|


# Client
|Type|Parameters|
|----|----------|
|state|players|
|bad info|failures|

# Not Yet Implemented
- Clientside rendering - calculates positions and obstructions server-side, than transmits the limited data, to prevent the player from using scripts to bypass
- Chunk management (Via rooms, probably)
- Captcha
- IP getter
- Remote connection, allowing for multiple regions?
- Skin storage (Limits size server-side, and emits the image info if it's not too large, allowing for it to be appended and hopefully rendered via canvas. Not sure on this one...
