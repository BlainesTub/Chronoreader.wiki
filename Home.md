# Introduction
Chronoreader is an android app designed for measuring reading speed against physical books, intended for users who wish to apply speed reading techniques, and measure their progress, any enjoy paperbacks or hardcopies. 
The user will start by determining the average number of words on each page of the book. Multiplying that by the number of pages read, and measuring the elapsed time of the reading session, the average reading speed in WPM can be calculated
There will be special cases where portions of the page will be filled with images, or chapter titles, skewing the word count. In these situations, the user will be able to manually input "partial pages", pages where only a portion of the page is full of wirds. These will help create a more accurate WPM measurement.

# Features
The first release will contain these features

## Main Menu
From the main menu, the user will have access to a few features
1. Start a new book
2. Continue Reading a book
3. View past books
4. View Personal Analytics

##  Start a new book
* User will be able to set basic book information
  - Title, Author, #Pages, Words Per page
  - Book type (novel, non-fiction)
  - Page Margin Sizes 
* On creating the new book, the book object will be saved

## Book Dashboard
* On the book dashboard, the user will be able to view all previous reading sessions
* User will be able to view book analytics, including a graph of reading speed over time
* User will be able to start a new reading session

## Book Reading View
* User will be able to start a timer for their reading session
* User can input start/end pages
* User can insert Partial Pages. The partial pages will appear in a scrollview on the readingView

## Reading Report
* Upon completion, a reading report will be generated, detailing book progress, pages read, words read, and reading speed.
* When finishing, the reading report will be saved, and the user will be taken back to the main menu

## Book Analytics
* Create a graph of reading speed over each session

## Overall Analyrics
* Create a graph of reading speed over time
* Create filters for different types of books. Eg. Novel, Non-fiction
