First of all, I found that I didn't pull the changes that make meld use patience algorithm, so, sorry, my fault (I upload as soon as possible).

The main concept on this is use de [PatienceSequenceMatcher](http://people.canonical.com/~mwh/bzrlibapi/bzrlib.patiencediff.PatienceSequenceMatcher.html) from bazaar.

Nowadays, reload when something is typed doesn't work, but Ctrl+R or menu/reload is a quick workaround

I found some changes are better detected by Myers algorithm, becouse, aparently, Patience ends by group near changes in a simple chunck.

Maybe the solution is implement a GUI like [Investigating Myers' diff algorithm: Part 1 of 2](http://www.nickbutler.net/Article/DiffTutorial1) to find why we continue to be smarter than any diff tool. (I think this is a situation where straight line is not the best solution)