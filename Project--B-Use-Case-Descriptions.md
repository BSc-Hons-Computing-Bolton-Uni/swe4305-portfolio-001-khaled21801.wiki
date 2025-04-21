Add A New Song

{| class="wikitable"
|+ Add a New Song Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| Add a new song 
| User 
| The user adds a new song to the music library by providing title, artist, and play count.
| The system must be running.
| 
* User selects “Add a new song”.
* System asks for song details.
* User inputs title, artist, and play count.
* System stores the song and confirms addition.
| The new song is added to the song list.
|}

Remove Song 

{| class="wikitable"
|+ Remove a Song Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| Remove a Song 
| User 
| The user removes a song from the playlist.
| The song must exist in the playlist.
| 
* User selects “Remove a song”.
* System asks for the song title.
* User enters the title.
* System removes the song if found, else shows an error message.
| The song is removed from the playlist.
|}

View All Songs

{| class="wikitable"
|+ View All Songs Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| View all songs 
| User 
| The user views a list of all songs.
| At least one song must exist in the playlist.
| 
* User selects “View all songs”.
* System displays all songs with details.
| The list of songs is displayed.
|}

View songs above play count

{| class="wikitable"
|+ View Songs Above Play Count Use Case
|-
! Use-Case !! Actor !! Description !! Preconditions !! Steps !! Postconditions
|-
| View songs above play count 
| User 
| The user views all songs with a play count above a specified number.
| Songs must exist in the playlist.
| 
* User selects “View songs above play count”.
* System asks for minimum play count.
* User enters a number.
* System filters and displays matching songs.
| Songs above the given play count are shown.
|}
