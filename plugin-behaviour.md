I must accept that I'm a script enthusiast. using something like [catdoc](http://www.wagner.pp.ru/~vitus/software/catdoc/) which comes with xls2csv too you can do

`$ meld <(catdoc file1.doc) <(catdoc file1(1).doc)`

and find differences. 

But when finally you change something in any of those files you must close meld and launch again that command line, which is not an elegant way to operate -if you need to do more than once is really annoying-.

plugin can be some kind of filter or preprocess who let meld reveal the underlying differences between files or directories. 

(e.g: preprocess to xls with catdoc on open and refresh file and do something reversed on save file)

Note that there is nothing implemented about this idea, It's only a proposal, but closed to acomplish due to that command line does its job really well.

Key concept: replace [open()](http://docs.python.org/library/functions.html#open) with the stdout from [os.system()](http://docs.python.org/library/os.html#os.system) call (configuring command launched in Meld prefs)