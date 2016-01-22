This is a really quick run through of using `pre` as your friendly code generator, document writer and general text mangler extraordinaire. Quick, only eight seconds left!

## 1. get pre

No time now! [Do it later](clone-pre).

## 2. Create a text file that ends with ".pre"

Use notepad to create a textfile with some embedded {language: blah blah :}.... um -- like this!!

    ## This is a simple markdown document

    It also contains some dynamically rendered regions, using pre.

    {powershell: 
    get-process | sort  -property WS -descending  | select -first 5
    :}

    Hey -- there's a list of some current processes!!


save it as Sample.txt.pre



## 3. run "pre"

Now, from powershell, run "pre"

You'll see that Sample.txt is created. And it was created by evaluating any section that were embedded in {*language*: :} tags.




## 4. It's not just for powershell... 

In the example above we used a {powershell: blah blah :} block, to run interpreted powershell.

But KNOW THIS my friend... 

`pre` is....

**EXTENSIBLE**

You can embed SQL, NimbleText Expressions.... and any thing else inside a .pre file.

## Done

Ok, got it?

Wanna learn more? Read the slightly more verbose [ten MINUTE tutorial](Ten-minute-tutorial) instead.