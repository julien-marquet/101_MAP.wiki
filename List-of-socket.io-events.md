# Emited by the server
*  _**connectedUsers**_: periodically send the list of all logged users on campus
   * Format : `{last_request: [Timestamp], array: [Array of obj]}`
*  _**error**_: report any error linked to the current session
   * Format : `[Error description]`
*  _**authSuccess**_: report a successfull authentication + the token and the method used to authenticate
   * Format : `{type: [String], token: [token]}`
# Listened by the server
*  (none)   