###The user detail view gives information pertaining to the selected user. The top half contains all tasks currently assigned to the user, the bottom half has private messages between the self and the user. The user detail view is accesed by selecting a user on the user view

###-(void)viewDidLoad
* sets the peers name in the label
* starts keyboard notifications

###-(void)prepareForSegue: UIStoryboardSegue, id
* if the segue is the "personalChatSegue" the SlackViewController's peerID is set to the user

###-(void)keyBoardDidShow:NSNotification
* keyboard stuff to let the container move out of the way

###-(void)keyboardWillHide: NSNotification
* put the container back