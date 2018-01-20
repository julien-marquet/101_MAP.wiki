# Emited by the server
*  _**connectedUsers**_: periodically send the list of all logged users on campus
   * Format : `{last_request: [Timestamp], array: [Array of obj]}`
*  _**authSuccess**_: report a successfull authentication + the token and the method used to authenticate
   * Format : `{type: [String], token: [token]}`
*  _**user.getted.infos**_: Send user infos fetched from the api
   * Format : `[Api object]`
----------------------

*  _**error**_: report any error linked to the current session
   * Format : `[Error description]`
*  _**error.fetch**_: When a fetch to the api failed
   * Format : `[Error]`
# Listened by the server
*  _**user.get.infos**_: Received when the client wants to receive a user infos
   * Format : `{userId: [Number], userToken: [token]}`