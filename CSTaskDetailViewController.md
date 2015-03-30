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

####-(IBAction) setYellow:id
* sets yellow button's alpha to 1
* sets all other color buttons alpha to .25
* sets priority color label to yellow
* sets priority color text to "Med Priority"

####-(IBAction) setGreen:id
* sets green button's alpha to 1
* sets all other color buttons alpha to .25
* sets priority color label to green
* sets priority color text to "low Priority"

####-(IBAction) addPicture:id
* brings user to camera controls
* changes image picker to allow editing

####-(IBAction)playAudio:id
* if view is in view mode play audioData

####-(void) configureAVAudioSession
* Creates new audio session
* activates audio session


####-(void) prepareForSegue: UIStoryboardSegue, id
* if "pictureTable" set picture header with current header
* if "commentSegue" send sourceTask to SlackTextViewController
* if "CSAudioPlotViewController2" set audio recorder and file name for sourceTask

####-(void)didFinishPickingMediaWithInfo: NSDictionary
* add image from imagePicker to transientTask
* save transient task images
* reload table view
* dismiss imagePicker

####-(void) displayPriority
* sets color and text of priority info on the screen