### The chat realm model stores the message text, creator name, recipient name, and creation date


####-(instanceType) initWithMessage:NSString, NSString, NSString
* sets all message info and returns self

####-(id) initWithCode: NSCoder
* decodes all information for the message and returns self

####-(void) encodeWithCode: NSCoder
* encodes all information for the message

####-(NSString)senderId
* returns sender of message

####-(NSString) senderDisplayName
* returns the display name of the message sender

####-(Bool)isMediaMessage
*returns no

####-(NSUInteger)hash
* retuns the hash value of the string

####-(NSString)text
* returns the message text

####-(NSString) toUser
* returns the recipient of the message if one exists 

