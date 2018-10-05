# Emited by the server
*  _**connectedUsers**_: periodically send the list of all logged users on campus
   * Format : `{last_request: [Timestamp], array: [Array of obj]}`
*  _**authSuccess**_: report a successfull authentication + the token and the method used to authenticate
   * Format : `{type: [String], token: [token]}`
*  _**user.getted.infos**_: Send user infos fetched from the api
   * Format : `[Api object]
## Game
*  _**game.player.fire**_: fire a bomb
   * Format : `{[hostname]: {type: "bomb"}}`
*  _**game.player.move**_: move a player
   * Format : `{[oldHostname]: null, [newHostname]: {player}}`
*  _**game.entities.delete**_: delete an array of entities
   * Format : `[Array of hostname]`
----------------------

*  _**error**_: report any error linked to the current session
   * Format : `[Error description]`
*  _**error.fetch**_: When a fetch to the api failed
   * Format : `[Error]`
# Listened by the server
*  _**user.get.infos**_: Received when the client wants to receive a user infos
   * Format : `{userId: [Number], userToken: [token]}`
## Game
*  _**game.launch**_: join the game
   * Format : `{usertoken}`
*  _**game.player.move**_: move player
   * Format : `{userToken, newPos, direction, oldPos}`
*  _**game.player.fire**_: fire a bomb
   * Format : `{userToken, pos}`