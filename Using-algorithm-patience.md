The main concept is use de [PatienceSequenceMatcher](http://people.canonical.com/~mwh/bzrlibapi/bzrlib.patiencediff.PatienceSequenceMatcher.html) from bazaar instead of the MyersSequenceMatcher implemented in meld.

Nowadays, reload when something is typed doesn't work, but Ctrl+R or menu/reload is a quick workaround while fix is provided.

Some cons too. I found some changes are better detected by Myers algorithm, becouse, aparently, Patience ends by group near changes in a simple chunck.

Maybe the solution is implement a GUI like [Investigating Myers' diff algorithm: Part 1 of 2](http://www.nickbutler.net/Article/DiffTutorial1) to find why we continue to be smarter than any diff tool. (I think this is one of those situations where straight line is not the best solution as a machine can suppose)

Read [Puzzle fun with levensthein-distance](https://github.com/nenopera/PatienceMeld/wiki/Puzzle-fun-whith-levensthein-distance) for more information.