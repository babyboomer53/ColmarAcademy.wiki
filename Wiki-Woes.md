
# Wiki Woes #

I had a repository named ColmarAcademy in which I created a Wiki. I noticed that some of the images in the pages I had created were not being displayed. Particularly vexing was the fact that the problem was isolated to the Wiki pages on GitHub. No images were being dropped when viewing the pages on my local system.

Eventually I noticed that the file name extension on one of the images that was not being displayed was in uppercase, while the reference to that file in the Wiki page had a lowercase extension. So, I changed the case of the filename in the Wiki page to match the case of the filename on disk. That worked! So, the question remained, why was this problem isolated to the Wiki pages on GitHub?

On my Dell laptop I'm running Windows 10. On Windows systems, file names are not case-sensitive. On other operating systems (e.g., UNIX and Linux) file names are case sensitive. Consequently, FILE.EXT is not equivalent to file.ext. So, to avoid problems in the future, I decided it might be prudent to adopt some naming conventions. Specifically, file names should be either all uppercase or all lowercase. I chose the latter.

In the directory where the image files were located, I ran the following command:

    for file in `find * -prune -print`; do mv $file `echo $file | tr '[:upper:]' '[:lower:]'`; done    

The "for" loop above will take all of the file names in the local directory and transliterate any uppercase characters it finds in those names to lowercase. This command can generate a few complaints, but they can be ignored. It's usually complaining when the name of the target file is already composed of all lowercase characters; which is tantamount to replacing a file with itself. Under those circumstances, the command will register a complaint and move on.

After converting all of the file names to lowercase and making the corresponding changes to the references in the Wiki pages, I pushed those pages to GitHub. Much to my dismay, the problem was not fixed.

At this point I figured my only viable option was to delete the Wiki and start over. Unfortunately, that was easier said than done. I couldn't find a way to delete the Wiki. I decided that, in order to get rid of the Wiki, I'd have to delete the entire project repository! :-(

I deleted the project repository in GitHub, which of course took the Wiki with it. After preserving essential files in the local Wiki repository, I deleted that directory. I re-created the GitHub project repository, and synchronized it with its local counterpart. I'll spare you the details of how I re-created the Wiki and its repository, but let it suffice to say that it worked.

There probably are a couple more observations I made that might be worth noting, but I've already spent more time fixing this than I expected. However, so that others might benefit, I always try to share as much of my experience as possible. Please consider this matter resolved.

