# Smart Home Rapid Prototype WebSocket API


##### The base URL follows this format:
##### _ws://[host:port]/[service_name]/socket (For general WebSocket)_
##### OR
##### _ws://[host:port]/[service_name]/webSocket (For WebSocket over SockJS)_



#### SUBSCRIBE /queue/isNearHome
* Functionality:
	Register a specific user to the specified destination '/queue/isNearHome'
* Request Parameters:
	none
* Converted Message:
	- (String): "push"

#### SEND /geoCoordinate
* Functionality: 
	Get the user's geographic location information and check whether he/she is in the vicinity of the pre-set area near home
* Request Parameters:
	- userSerialNum(int): unique user serial number
	- longitude(double): longitude value where the user is located
	- latitude(double): latitude value where the user is located