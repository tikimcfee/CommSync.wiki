###The Session manager is responsible for managing all session and peer data. The session manager handles sessions as well as invites, peer history and sending data to peers.


####-(CSSessionManager) initWithID:NSString
* gets personal peer ID
* sets up data analyzer and data handling delegate
* sets up service advertiser and browser
* begins browsing for peers as well as advertising to peers
* creates dictionary of connected peers and peer historyh
* creates deferment dictionary
* sets up the default realm and the peer history realm
* puts all peers from the peer history realm into the peer history dictionary
* returns itself

####-(CSSessionManager) initwithID:NSString securityID:NSArray andEncryptionPreference:MCEncryptionPreference
* logs that the wrong inizializer is being used
* returns nil

####-(void) sendPulseToPeers
####CURRENTLY EMPTY

####-(void)sendDataPacketToPeers:NSData
* for all of the users sessions with at least one person in it the data will be send to the first peer in the session

####-(void)sendSingleDataPacket:NSData toSinglePeer:MCPeerID
* look up the MCPeerID if it doesnt exist in the session names return
* otherwise get the peerID and send data to the peer

####-(void) sendNewTaskToPeers:CSTaskTransientObjectStore
* if there are no sessions return
* archive the task into NSData
* log the size of the task
* persist the task to disk and get a NSURL
* makes an array of MCSessions and sends resource url to all peers

####-(void) sendSingleTask:CSTaskTransientObjectStore toSinglePeer:MCPeerID
* if there are no sessions return
* gets MCSession of MCPeerID
* Archives the transient task to NSData
* reports size of task
* persists the task to disk and get a NSURL
* sends task to the session of the single peer in the session of MCPeerID (WHY NOT JUST PEERID?)



