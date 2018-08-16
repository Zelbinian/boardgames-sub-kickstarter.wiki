## Tools

 - [R](https://cran.r-project.org/)*
 - [RStudio](https://www.rstudio.com/)
 - [Reddit Enhancement Suite](https://redditenhancementsuite.com/)*
 - A text editor (I suggest [Notepad++](https://notepad-plus-plus.org/) but any will do)
 - GitHub
 
_* = required_

## Procedure

### Running The Script

Note: these instructions assume you're using RStudio. If you already have experience running R direct from the command line you probably don't need half of these instructions anyway. If you're not experienced at that, definitely download RStudio - it's free.

1. **Make sure you have the latest version of the kicktraqProcessing.r file**. I suggest doing this by cloning this repo and pulling down any changes before running the script, but you can also download it directly if you wish.
2. **Load kicktraqProcessing.r into RStudio**. 
3. **Verify your working directory**. The script will generate a few text files. To make sure you know where they'll end up, type `getwd()` in the Console in the lower left corner of RStudio. If that location is not where you want the files to end up, type `setwd("~/directory/location/you/chose/as_a_string")`, replacing my goofy example text with where you want the files to go.
3. **Source the file.** It's a small button in the upper right hand corner of the editing window that says "Source." ![The top tab of the RStudio editing window, highlighting the location of the Source button in the upper right](https://i.imgur.com/ViHhoQ4.png) If this is the first time you're running the script, it will install any necessary packages that you do not currently have installed.
4. **Run the command to generate the post.** Do this by typing one of the following in the Console in the lower left section of RStudio:
    - If running the script the same day you are posting, type: `output <- createKsPost()`
    - If, like I often do, you are running the script the night before, you need to tell the function to pretend that it's tomorrow so it will grab the correct date range of projects. type: `output <- createKsPost(today() + 1)`. (There may be other ways of passing the idea of 'tomorrow' to the script, but this is simple and works consistently. Just know that the function expects an object of type Date.)
    - Note: `output` is just a variable name, you can call it anything you want. Usually, you won't have to do anything with this, but this object saves the raw tables created before they are written out to the file. These are there in case something in the file gets deleted by accident, you can look at the tables and see what data was included before you edited anything.
5. **Verify the files were created.** In the directory you figured out in step 3, you should see two files: `kspost.txt` and `kspostlog.txt`. (You can ignore any warnings that appear in the Console. I'm working on eliminating those, but they don't affect anything.) Open up the `kspost.txt` file and double check that there are two lists in there, one for "Ending Soon" and one for "New This Week".

### What To Do If Something Goes Wrong

**Contact me.** Debugging someone else's program is a pain in the crotch, you shouldn't have to do that. Just get in contact with me [via Reddit](https://www.reddit.com/user/Zelbinian) and I'll come to the rescue. 

If you're feeling brave, though, here's what you can do to try and figure out what the problem is yourself:
1. Check the error messages that appear in the console. Sometimes these are cryptic, but usually helpful.
2. Check the `kspostlog.txt` file. It will at least give you a clue about where in the execution things went wrong.

_**Important note**_: if the script stops mid-execution, type `sink()` in the console before running it again. If you don't everything you type in the console will end up in the `kspost.txt` file. (This is hella janky, I know, but I'm not sure how to fix it yet.)

### Editing the Post

Building the raw post is the easy part, especially after you've done it a time or two. You just type a thing in the RStudio console and the script does the rest. However, the script grabs _every_ project listed in the tabletop games category on Kickstarter (within a time window) and there are always projects that need to be removed from the lists. You'll also want to make annotations for some projects. 

This process usually takes me 1-1.5 hrs, but you might want to allow for 2. Here's what to do:

1. **Open the `kspost.txt` file** if you haven't already done so.
2. **First focus on the Ending Soon list**.
    1. **Eliminate projects outside the ending soon date range.** The script grabs a little extra on either side of the date range, just to compensate for any time zone shenanigans so we can make sure to include everything that should be in there. For example, if you're posting on Sunday Aug 5th 2018, the final Ending Soon list should have projects ending between Aug 6 - Aug 12. Initially, you'd have a few projects in the list that end on the 5th and a few that end on the 13th and those need to be deleted.
    2. **Eliminate projects that likely won't fund**. I use a sliding scale. Projects that end on Monday need to be at least 65% funded, falling off 5% each day. So anything lower than 35% will be cut. (Note: you'll want to use some discretion, though. For instance, projects that aren't asking for a lot of money are sometimes included anyway if they seem cool but overlooked. The sudden influx of thousands of Redditors can totally tip a project like that over the edge no matter how much money it's made so far.) Notepad++ can make this step little easier. Hit ctrl-f, go over to the 'Mark' tab, type a percent sign (%) in the text box, and click 'Mark All.' This will help your eyes find the funding percentage for each project.
    3. **Open project links one by one**. (Yes, this sucks as much as it sounds like it sucks.) For Ending Soon projects you're just checking a couple of things:
        - _Is this a board game project?_ If not, it should probably be deleted. I do sometimes include some RPGs, some minis-only projects, or cool accessories like metal coins or whatnot, but I try to keep them to a minimum. Usually no more than one or two of each. I always eliminate RPG modules/supplements or anything that requires 3D printing. But feel free to use your own judgement. If it's easier, you can just give everything that's not a board game the axe.
        - _How many times has this project been attempted?_ The project creator info is in the upper left of the Kickstarter page. If it says "First Created" cool, you're done. If not, click on the number of projects (circled in red in the image) and check to see if this project has been posted before. If so, you'll want to include in the comments column (after the link to kicktraq) \`#take\` and include a number for how many times it's been attempted. So if it's the 3rd time the project has been posted, you'll type in \`#take3\` (which will appear like this in the post: `#take3`).
![A cropped header of a Kickstarter project, highlighting the creator identification area in the upper left corner](https://i.imgur.com/1fQofxB.png)
        - _Is this a reprint, expansion, or a new edition?_ If so, you just need to include a tag in the comments column (again, the last one, right after the kicktraq link) that says so. (I.e. a reprint has the `#reprint` tag, a 2nd edition has the `#2.0` tag.)
    4. **Count the number of projects left in the Ending Soon list.** If you're using Notepad++ or some other text editor that includes line numbers, this is much easier. Make a note of this number someplace, you'll use it later. (Also, it's a good idea to save the file at this point, just in case your computer locks up or crashes.)
3. **Now focus on the New This Week list.** 
    1. **Open project links one by one**. (Yes, this shit again.) You're gonna be asking yourself the same questions and doing the same things you did for the Ending Soon projects, plus one more:
        - _Does this look like a trainwreck?_ You'll have to evaluate each project a little bit closer than you did for the previous list. Note that I set the bar real low here. If the project includes some examples of what the final product might look like (even if it's crappy, prototype-level graphic design), does at least a passable job of explaining what the heck it is, and isn't just a Cards Against Humanity or Monopoly clone, it gets a pass. Otherwise it gets the dreaded `#lolwut` tag. Pro tip: if it's just a video and a wall of text, it's almost certainly getting the `#lolwut` tag. The only exception to these criteria is if the project has funded. If they successfully funded their project, who am I to say it's silly? Note: This is how _I_ judge whether projects are `#lolwut` or not. Feel free to use your own judgement.
    2. **Count the number of projects left in the New This Week list.** If you're using Notepad++ or some other text editor that includes line numbers, this is much easier. Make a note of this number someplace, you'll use it later. (Also, it's a good idea to save the file at this point, just in case your computer locks up or crashes.)

That's it for this part - you're in the home stretch.

### Posting to Reddit

There's a few steps here, but they're comparatively quick and easy.

1. **Go to the /r/boardgames subreddit and click "Create a New Discussion"**. Do _not_ use the redesign. You'll need the Reddit Enhancement Suite (RES) big editor feature which is not yet available on the redesign.
2. **Copy-paste the current contents of kspost.txt into the post body.**
3. **Click the "Big Editor" button.** If you don't see this, you haven't been following instructions. ;) Make sure you have RES installed and you're using the old Reddit. Once you click it, you'll immediately see why I have you do this: it lets you preview the table!
4. **Scroll through the preview table and make sure there's no formatting issues.** This is most commonly caused by a project using a pipe character (`|`) inside the text of their title or description. This character is the column separator for Reddit tables, so an extra one being included screws things up. If this happens, just replace it with a dash (`-`) and that should fix it.
5. **Include BGG links for projects that are reprints, expansions, or new editions.** You'll have to manually go to BGG and grab these. Yup, it's a chore.
6. **Sort the Ending Soon list by number of backers**. (Yes, this is an RES feature. RES is awesome.) You'll probably have to click twice to sort descending. Note the name of the board game project that has the most backers.
7. **Sort the New This Week list by number of backers**. You're doing the same thing here, noting the name of the board game project that has the most backers.
8. **Click "close" in the big editor**. No, _don't click save_. That will try to submit the post. You don't want to do that because you don't have a title yet.
9. **Construct the title.** Here's an example (that also links to the post so you can see what it looks like for reals): [Kickstarter Roundup: Aug 12, 2018 | 31 Ending Soon (including: Trogdor!! The Board Game) & 33 New This Week (including: Bargain Quest Second Printing)](https://www.reddit.com/r/boardgames/comments/96ngus/kickstarter_roundup_aug_12_2018_31_ending_soon/). Hopefully where to include the little notes you made along the way is obvious. :) (And, obviously, put the title in the place where the title goes for the post.)
10. **Post it.** You're done. Sit back and watch the comments roll in.