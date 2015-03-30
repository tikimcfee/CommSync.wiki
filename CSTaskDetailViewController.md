###The CSTaskDetailViewController is responsible handling viewing and editing already completed tasks. It is viewable after selecting a task from the Task List View. Always takes in a source task from the task list

####-(void)viewDidLoad
+ Creates transient task from source task
* sets header to 1/3 of screen size
- scrolls comments to bottom
* registers use of CSChatTableViewCell
* sets up headerView
* sets up audio delegate
* gets images from transient task

####-(void)audioPlayerDidFinishPlaying:AVAudioPlayer, Bool
* when the audioPlayer finishes playing set it to nil

####-(NSInteger, UITableView)numberOfRowsInSection:UITableView, NSInteger
* creates rows in table for each comment
* if in edit mode the table becomes empty

####-(UITableViewCell, UITableView)cellForRowAtIndexPath:NSIndexPath
* inserts the comments for the task into the table

####-(CGFloat, UITableView) heightForRowAtIndexPath: NSIndexPath
* sets the height of the cell to automatic height

####-(void) didRecieveMEmoryWarning
* gets memory warning from device

####-(void) setImagesFromTask
* sets the embedded TaskPictureTable's images to the images fro the transient task

####-(IBAction)editMode:id
* alternates the page between editable mode and view mode
* When the view is returned to view mode all changes are saved to the sourceTask

####-(IBAction) setRed:id
* sets red button's alpha to 1
* sets all other color buttons alpha to .25
* sets priority color label to red
* sets priority color text to "High Priority"
