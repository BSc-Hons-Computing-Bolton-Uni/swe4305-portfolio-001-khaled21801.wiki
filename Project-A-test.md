|| **Test Case** || **Description** || **Input** || **Expected Result** || **Pass/Fail** ||

| TC1 | Add a new song | Title: "New Song", Artist: "New Artist", Play Count: 500 | Song is added and listed when printing all songs |  |

| TC2 | Remove a song that exists | Title: "Song A" | Song A is removed successfully |  |

| TC3 | Remove a song that does not exist | Title: "Nonexistent Song" | "Song not found" message is displayed |  |

| TC4 | Print all songs when list has songs | (after adding 10 songs) | All songs are printed with correct title, artist, play count |  |

| TC5 | Print all songs when list is empty | (after removing all songs) | "No songs available" message is displayed |  |

| TC6 | Print songs over given play count where matches exist | Play count > 15 | Songs with more than 15 plays are printed |  |

| TC7 | Print songs over given play count where no matches exist | Play count > 1,000,000 | Message: "No songs found with more than 1000000 plays" |  |

| TC8 | Invalid menu choice | Input: 9 | "Invalid choice. Please try again." message is shown |  |