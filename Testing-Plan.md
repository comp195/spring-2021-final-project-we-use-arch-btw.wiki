The following criteria were evaluated:
* Ability to add individual movies to the library
* Ability to add all movies in a folder to the library
* Ability to edit existing files in the library
* Ability to play movies in their library

## Test Environment

Two test environments were used. The first of which was an Ubuntu 21.04 (hirsute hippo) virtual machine running the GNOME desktop environment. The second test environment that was used was an Arch Linux (rolling) physical machine running DWM (dynamic window manager).  The third test environment that was used was a KDE Neon (Based on Ubuntu LTS 20.04) virtual machine running the KDE desktop environment. All behavior was verified across both of these environments and any discrepancies in behavior was rectified.

## Adding Individual Movies

When adding an individual movie to their library, users should be able to select a single video file from their hard drive and have it be automatically recognized by the app based off of its file name. If the movie could not be automatically determined, the "clean" version of the file is populated in a search box for users to manually find and match the video. If the movie title can be automatically determined, it will be populated in the search field of the search box for users to adjust in case the automatically determined title is incorrect.

### Remarks
This was tested across a variety of file formats from various public trackers, a subset of which are in the table below
| File Name | Expected Name | Actual Name | Remarks |
| --------- | ------------- | ----------- | ------- |
| Sharpay.mp4 | Sharpay's Fabulous Adventure | Sharpay | This movie could not be matched and the file name was inserted into the search bar |
| District 9 (2009).m4v | District 9 | District 9 | The movie was identified correctly |
| Ghostbusters (1984) Bluray-1080p.mp4 | Ghostbusters | Ghostbusters | The movie was identified correctly |
| Elysium (2013).mkv | Elysium | Elysium | The movie was identified correctly |
| Face.Off.(1997).[..x264..].mkv | Face/Off | Face Off | The movie was not identified correctly, as it was missing the slash in the title. However, the correct movie details were picked up by the search API |

## Adding A Folder

When adding a folder to their library, a user should be able to select a folder from their hard drive. After selecting a folder, the app will recursively walk the folder tree, looking for movies to add to the library. During this discovery process, a progress bar should be displayed to the user informing them of the current state of the folder search process.

After all files have been discovered, the user is presented with a dialog box, where they can confirm and optionally edit the automatically determined movies. If a movie could not be automatically determined, it is not included in this list. If a movie that a user does not wish to add to their library is picked up, the user can click a button to remove the item from the list.

### Remarks
A folder with the following files was tested: `District 9 (2009).m4v`, `Elysium (2013).mkv`, `Ghostbusters (1984) Bluray-1080p.mp4`, `testing.mp4`. With this set of files, `District 9`, `Elysium` and `Ghostbusters` correctly show in the dialog presented after initial discovery. `testing.mp4` is not included. Additionally, each individual file can be re-matched successfully by clicking the edit button in the listing.

## Editing a Media Entry

A user should be able to select a video in their library, which brings up the details. From this details page, the user can select the edit button. This edit button will bring up a dialog that allows the user to edit all aspects of the media information: title, year, plot, etc. After editing the media, they should be able to hit "Save" and save the edited media.

### Remarks
The user can successfully edit all fields in the edit dialog. Additionally, updating the poster works correctly.


## Playing Files

A user should be able to select a video in their library and click the "Play" button. After clicking the play button, the user's default media player will open and the movie will begin playing. Additionally, in the app, the play count will be incremented, and the movie's state set to "watched"

### Remarks

Two tests were performed. The first of which with a movie that is in the "unwatched" state with 0 plays. After clicking Play, the movie is now in a watched state with 1 play recorded. The second test has a movie in the "watched" state with 3 plays. After clicking play, the movie is still in the watched state with 4 plays. This behavior is correct.


## General Remarks

No code changes were needed as a result of this testing plan.