###GET /channels
Returns a list of scanned channels

###POST /scan
Update the list of channels

###GET /status
Returns the current channel

###POST /tune
Changes the tuner to the specified channel.  

###GET /recording/status
Returns whether or not we are recording

###GET /recording/statistics
Returns some statistics about the recording

###POST /recording/start
Begins recording to the specified filename, for the specified duration

###POST /recording/stop
Stop recording, even if a previously specified duration has not elapsed