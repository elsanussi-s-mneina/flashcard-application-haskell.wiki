# 
1. Cloning the code.
2. Running the unit tests
3. Running the program
4. Showing the git log.

## Cloning the repository
```console
Elsanussis-MacBook-Pro:Haskell_Today_temp elsanussimneina$ git clone https://github.com/elsanussi-s-mneina/flashcard-application-haskell.git
Cloning into 'flashcard-application-haskell'...
remote: Enumerating objects: 261, done.
remote: Counting objects: 100% (261/261), done.
remote: Compressing objects: 100% (156/156), done.
remote: Total 261 (delta 131), reused 198 (delta 70), pack-reused 0
Receiving objects: 100% (261/261), 29.33 KiB | 2.25 MiB/s, done.
Resolving deltas: 100% (131/131), done.
Elsanussis-MacBook-Pro:Haskell_Today_temp elsanussimneina$ ls
flashcard-application-haskell
Elsanussis-MacBook-Pro:Haskell_Today_temp elsanussimneina$ cd flashcard-application-haskell/
Elsanussis-MacBook-Pro:flashcard-application-haskell elsanussimneina$ ls
LICENSE				remember-the-letter-haskell
README.md
Elsanussis-MacBook-Pro:flashcard-application-haskell elsanussimneina$ cd remember-the-letter-haskell/
Elsanussis-MacBook-Pro:remember-the-letter-haskell elsanussimneina$ ls
ChangeLog.md	Lesson.tsv	Setup.hs	package.yaml	stack.yaml
LICENSE		README.md	app		src		test
```

## Running the unit tests
``` console
Elsanussis-MacBook-Pro:remember-the-letter-haskell elsanussimneina$ stack test
Building all executables for `remember-the-letter-haskell' once. After a successful build of all of them, only specified executables will be rebuilt.
remember-the-letter-haskell-0.1.0.0: configure (lib + exe + test)
Configuring remember-the-letter-haskell-0.1.0.0...
remember-the-letter-haskell-0.1.0.0: build (lib + exe + test)
Preprocessing library for remember-the-letter-haskell-0.1.0.0..
Building library for remember-the-letter-haskell-0.1.0.0..
[1 of 2] Compiling Lesson           ( src/Lesson.hs, .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/Lesson.o )
[2 of 2] Compiling Paths_remember_the_letter_haskell ( .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/autogen/Paths_remember_the_letter_haskell.hs, .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/Paths_remember_the_letter_haskell.o )
Preprocessing executable 'remember-the-letter-haskell-exe' for remember-the-letter-haskell-0.1.0.0..
Building executable 'remember-the-letter-haskell-exe' for remember-the-letter-haskell-0.1.0.0..
[1 of 2] Compiling Main             ( app/Main.hs, .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-exe/remember-the-letter-haskell-exe-tmp/Main.o )
[2 of 2] Compiling Paths_remember_the_letter_haskell ( .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-exe/autogen/Paths_remember_the_letter_haskell.hs, .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-exe/remember-the-letter-haskell-exe-tmp/Paths_remember_the_letter_haskell.o )
Linking .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-exe/remember-the-letter-haskell-exe ...
Preprocessing test suite 'remember-the-letter-haskell-test' for remember-the-letter-haskell-0.1.0.0..
Building test suite 'remember-the-letter-haskell-test' for remember-the-letter-haskell-0.1.0.0..
[1 of 3] Compiling LessonTests      ( test/LessonTests.hs, .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-test/remember-the-letter-haskell-test-tmp/LessonTests.o )
            
test/LessonTests.hs: warning:
    Could not specialise imported function ‘hspec-core-2.6.1:Test.Hspec.Core.Example.safeEvaluateExample1’
    Probable fix: add INLINABLE pragma on ‘hspec-core-2.6.1:Test.Hspec.Core.Example.safeEvaluateExample1’
[2 of 3] Compiling Main             ( test/Spec.hs, .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-test/remember-the-letter-haskell-test-tmp/Main.o )
[3 of 3] Compiling Paths_remember_the_letter_haskell ( .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-test/autogen/Paths_remember_the_letter_haskell.hs, .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-test/remember-the-letter-haskell-test-tmp/Paths_remember_the_letter_haskell.o )
Linking .stack-work/dist/x86_64-osx/Cabal-2.4.0.1/build/remember-the-letter-haskell-test/remember-the-letter-haskell-test ...
            
remember-the-letter-haskell-0.1.0.0: copy/register
Installing library in /Users/elsanussimneina/Code/Haskell_Today_temp/flashcard-application-haskell/remember-the-letter-haskell/.stack-work/install/x86_64-osx/lts-13.27/8.6.5/lib/x86_64-osx-ghc-8.6.5/remember-the-letter-haskell-0.1.0.0-IZ7sWHR7HFzLpBPsgNoCp8
Installing executable remember-the-letter-haskell-exe in /Users/elsanussimneina/Code/Haskell_Today_temp/flashcard-application-haskell/remember-the-letter-haskell/.stack-work/install/x86_64-osx/lts-13.27/8.6.5/bin
Registering library for remember-the-letter-haskell-0.1.0.0..
remember-the-letter-haskell-0.1.0.0: test (suite: remember-the-letter-haskell-test)
            
Progress 1/2: remember-the-letter-haskell-0.1.0.0
showFlashcard
  should return the front side then a pipe character then the back side
showFlashcardFront
  should return "one" when the front side is "one"
  should return "three" when the front side is "three"
showFlashcardBack
  should return "five" when the back side is "five"
  should return an empty string when the back side is empty
tabSeparatedValuesOfFlashcard
  should return tab then new line when the front side and back side are empty
  should return "turtle" then tab then new line when the front side is "turtle" and the back side is empty
  should return "turtle" then tab then "fox" then new line when the front side is "turtle" and the back side is "fox".
tabSeparatedValuesToFlashcard
  should return a flashcard with turtle on the front side and fox on the back side when given turtle then a tab then fox then a new line.
  should return a flashcard with rabbit on the front side and snail on the back side when given rabbit then a tab then snail then a new line
  should not crash when given rabbit then a new line, it should just set the back to blank, and the front to "rabbit".
tabSeparatedValuesToLesson
  should give an empty list when given an empty string
  should give an 3 element list when given 3 lines
tabSeparatedValuesOfLesson
  should return an empty string when given an empty list
  should return three lines when given a 3-element list
frontSummary
  should return an empty string when given an empty list
  should return "one" followed by a new line when given a list with a single flashcard whose front side is "one" 
  should return "a" followed by a new line followed by a "b" followed by a new line when given a list with a two flashcards the first one with front side is "a" the second one with front side "b"
backSummary
  should return an empty string when given an empty list
  should return red followed by a new line followed by blue when given a list with two flashcards: the first one with back side equal to red, the second one with back side equal to blue
lessonSummary
  should,return the front side then a pipe character  then the back side of the first card  followed by a new line followed by the front side  then a pipe character then the back side of second card
  should return three lines when given a list of three cards
addFlashcardToLesson
  should return a list with one more flashcard
  should return a list with the flashcard at the end of the original list

Finished in 0.0025 seconds
24 examples, 0 failures
                                                 
remember-the-letter-haskell-0.1.0.0: Test suite remember-the-letter-haskell-test passed
Completed 2 action(s).   
```

## Running the program
``` console                        
Elsanussis-MacBook-Pro:remember-the-letter-haskell elsanussimneina$ stack run
Welcome to Remember the Letter (Haskell)

Enter 'open' if you want to open a lesson file
Enter 'n' if you want to create a new lesson.

> open
Enter a name for a file to open:
> Lesson.tsv
Enter 'a' to show both front and back of each card.
Enter 'f' to show the front of each card.
Enter 'b' to show the back of each card.
Enter 'add' to add a flashcard.
Enter 'save' to save all flashcards
Enter 'x' to exit the application.

> a
Printing Lesson summary:
the | le/la
a | un/une

Enter 'a' to show both front and back of each card.
Enter 'f' to show the front of each card.
Enter 'b' to show the back of each card.
Enter 'add' to add a flashcard.
Enter 'save' to save all flashcards
Enter 'x' to exit the application.

> f
Print only fronts of each card:
the
a

Enter 'a' to show both front and back of each card.
Enter 'f' to show the front of each card.
Enter 'b' to show the back of each card.
Enter 'add' to add a flashcard.
Enter 'save' to save all flashcards
Enter 'x' to exit the application.

> b
Print only backs of each card:
le/la
un/une

Enter 'a' to show both front and back of each card.
Enter 'f' to show the front of each card.
Enter 'b' to show the back of each card.
Enter 'add' to add a flashcard.
Enter 'save' to save all flashcards
Enter 'x' to exit the application.

> add
Adding a flashcard...
Enter the front side:
> red
You entered the following for the front side: (red)
Enter the back side:
> rouge
You entered the following for the back side: (rouge)
Done adding flashcard.
Enter 'a' to show both front and back of each card.
Enter 'f' to show the front of each card.
Enter 'b' to show the back of each card.
Enter 'add' to add a flashcard.
Enter 'save' to save all flashcards
Enter 'x' to exit the application.

> save
Enter a name for a file to save to:
> Lesson2.tsv
Saving flashcards to file called 'Lesson2.tsv'
Done writing to file named Lesson2.tsv
Enter 'a' to show both front and back of each card.
Enter 'f' to show the front of each card.
Enter 'b' to show the back of each card.
Enter 'add' to add a flashcard.
Enter 'save' to save all flashcards
Enter 'x' to exit the application.

> x
Elsanussis-MacBook-Pro:remember-the-letter-haskell elsanussimneina$ ls
ChangeLog.md				app
LICENSE					package.yaml
Lesson.tsv				remember-the-letter-haskell.cabal
Lesson2.tsv				src
README.md				stack.yaml
Setup.hs				test
Elsanussis-MacBook-Pro:remember-the-letter-haskell elsanussimneina$ 
```

## Showing the git log

``` console
Elsanussis-MacBook-Pro:remember-the-letter-haskell elsanussimneina$ git log
commit 29ced9e4473c38322c0e730a2ee564cd7402b982 (HEAD -> master, origin/master, origin/HEAD)
Author: elsanussi-s-mneina <52800671+elsanussi-s-mneina@users.noreply.github.com>
Date:   Wed Jul 24 21:56:08 2019 -0400

    minor: spacing
```
I only showed the current commit in the output.