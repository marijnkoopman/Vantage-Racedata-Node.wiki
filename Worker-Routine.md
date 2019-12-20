@new message:

Outermost *if* catches typeName and assigns special actions to some message types. *If* inside checks for competitionId and distanceId. When no distanceId is present it assigns the message to a competition. When distanceId is present an inner if checks whether heat is present. It either assigns message to a distance, or progresses to an inner *if* which checks for a raceId. Then message is assigned to either a heat or a race.

Next an updater loop checks for each presented object whether it has or hasn’t changed. At the end of this loop al changed values are pushed to the socket by their respective worker functions.