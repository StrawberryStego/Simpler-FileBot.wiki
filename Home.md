# Wiki
Simpler FileBot renames movies & TV shows using TheMovieDB, OMDB, TVMaze, and locally (Using data gathered through the file's name).

## Instructions
**1.** Drag in media files or use the [**📁 Browse Files ...**]  button to add media files.

**2.** Click [**Match 🗃️**] to bring up the database matching popup.

**3.** Choose the database that you want to match to.<br>*Note: TheMovieDB & TVMaze are most reliable*.

**4.** Once the *Output Filenames* box has been populated, click [**Rename 🖋️**] to rename your files.

## FAQ

### **1. I clicked on a database and nothing appeared in *Output Filenames*. What gives?**
This means that the chosen database did not contain information about your files. Try another database!
<br><br>

### **2. What does *Use only the file's name for metadata analysis* mean?**
By default, Simpler FileBot takes preceding folder names into account, e.g., C:/Shows/The West Wing/Season 1/S01E01.mkv. However, there are instances where the filename contains all the information needed, and the previous folders only add noise/confusion for the analyzer. This option allows you to solely use the filename, e.g., The.West.Wing.S01E01.mkv, for better accuracy.
<br><br>

### **3. In the [Match 🗃️] popup, what does *Absolute TV Order?* mean?**
An example might explain this easier. The anime *Fairy Tail (2009)* has almost 200 episodes. Some databases split these episodes into seasons. Some, in one big, giant season. If the database order went: S01E30 -> S02E01, *Absolute TV Order* can convert S02E01 to S01E31, to maintain the one big, giant season format, to better fit the naming convention for your files.
<br><br>

### **4. I got a *Cannot rename both movies and tv series at the same time!* or a *Cannot rename multiple tv series at the same time!*.**
Attempting to handle multiple media types or multiple tv shows at the same time proved to be too complex for development. I decided to make it simple by only allowing a rename for movies ***or*** tv shows, and only allowing a rename for one tv show at a time. However, you can rename multiple seasons for one tv show at the same time!
<br><br>

### **5. Why the heck am I getting a prompt for an API key?**
TheMovieDB and OMDB require an API key to use. You just need to make an account with each website and/or click on the links in the Github's README.
<br><br>

### **6. I have a problem or bug not listed here, or there's something I want to ask.**
Feel free to make a post in the *Issues* tab in Github, or email me at dtstego@gmail.com.


***


This is my pet project to solve an issue that has plagued me for years. I do try to work on this as much as possible but I'm currently trying to balance work! However, I will try to support this project as much as possible and at the very least, solve the most urgent issues/bugs.