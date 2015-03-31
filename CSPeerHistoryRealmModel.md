###The CSPeerHistoryRealmModel holds the info of any peers for use with a peer history dictionary **Most likely will be changed to a general CSUserInfoRealmModel**

####-(instancetype) initWithMessage: NSData
* sets the peer id with the data taken in

####-(id) initWithCode:NSCoder
* decodes the peer id and returns self

####-(void) encodeWithCode:NSCoder
* encodes peerID