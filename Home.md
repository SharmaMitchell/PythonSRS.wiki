Welcome to the PythonSRS wiki!
**About the project:**
This is an SRS (Spaced Repetition System) that I created over a weekend. The project currently (as of 1/1/2022) allows a user to access & review words from a "deck" stored in a simple tsv file. I recently added a feature which tracks a users "word familiarity" by keeping & updating a "score" associated with each word in the tsv file. Low familiarity words are prioritized during review. I've also added a feature which allows users to add words to their "deck" within the program, without having to access the tsv file manually.

**Features to add:**
* Complete - Again/Good/Easy options (to determine word familiarity, calculate familiarity "score" per word)
* Complete - Review priority (based on correct/incorrect reviews, familiarity score)
* Complete - Add words to "deck" within program
* Review interval (based on familiarity score)
* Choose from multiple "deck" files
* Toggle-able timer during review (automatically show answer after X seconds)

**Possible Improvements:**
* GUI (button positioning, fonts)
* Display Japanese characters (tkinter doesn't seem to like unicode, may be hard to implement this)