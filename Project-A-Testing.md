For this part I have added a J Unit Test:

**Test Song Title **

 
<img width="949" alt="test Song Title" src="https://github.com/user-attachments/assets/ed99b1dd-a35b-4198-be96-607e5ac43f61" />


Test: Verifies that the get Title method of the Song object returns the correct song title.
Assertion: Checks that the title returned by getting Title is "Song A".


**Evidence of Test Pass**

<img width="908" alt="pass test Song Title" src="https://github.com/user-attachments/assets/dd73c696-57c6-4e6f-82c7-a7e38ceb1e76" />


**Test Play Count**

<img width="800" alt="test Play Count" src="https://github.com/user-attachments/assets/76e06013-eac0-4da7-860b-600124185b59" />

Test: Verifies that the get Play Count method of the Song object returns the correct play count.
Assertion: Check that the play count returned by get Play Count is 1000.

**Evidence of Test Pass**


<img width="950" alt="Pass test Play Count" src="https://github.com/user-attachments/assets/5bf5dfe4-bccb-45fa-8823-e97252e5de87" />

**Test To String**


<img width="938" alt="test To String" src="https://github.com/user-attachments/assets/f163245c-b82e-4756-982c-69f897fd19e8" />


Test: Verifies the to String method of the Song object to ensure it returns a properly formatted string with title, artist, and play count.

Assertion: Compares the output of the string with the expected string "Title: Song A, Artist: Artist A, Play Count: 1000".


**Evidence of Test Pass**


<img width="946" alt="pass test To String" src="https://github.com/user-attachments/assets/26dfb3c3-f5a1-42b3-83be-6b699830b0dd" />


** Test Add Song**


<img width="937" alt="test Add song" src="https://github.com/user-attachments/assets/aab7d33c-6eac-4d3f-acfa-cd6f36d97ee3" />


Test: Verifies the add Song method of the Music Streaming App class.
Creates a new song (Song X) and adds it to the app.
Assertions:
Verifies that the song has been added to the list (size of songs is 1).
Check that the details of the added song match the expected title, artist, and play count.


**Evidence of Test Pass**
..................................


**Test Remove Song**


<img width="959" alt="test Remove Song" src="https://github.com/user-attachments/assets/6aa57ff1-2221-4724-a401-8616c69d0be9" />

Test: Verifies the remove Song method of the Music Streaming App class.
Adds a song, then removes it and checks the list size.
Attempts to remove a non-existent song and ensures the list remains empty.

**Evidence of Test Pass**

.................................

**Test Print All Song**


<img width="956" alt="test Print All Songs" src="https://github.com/user-attachments/assets/7a5100fa-2364-42ba-8c18-f9ec4e30aa1b" />


Test: Verifies the print All Songs method by adding two songs and checking if they are printed correctly.
Assertion: Compares the captured printed output to the expected string format.


**Evidence of Test Pass**

................................

**Test Print Songs Above Play Count**


<img width="953" alt="test Print Songs Above Play Count" src="https://github.com/user-attachments/assets/69971332-41d5-416b-a55a-1cac57d0d741" />

Test: Verifies the print Songs Above Play Count method by checking if songs with a play count above the threshold (5000) are printed.
Assertion: Compares the printed output with the expected result for songs with a play count above 5000.

**Evidence of Test Pass**
................