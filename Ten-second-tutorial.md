This is a really quick run through of using `pre` as your friendly code generator, document writer and general text mangler extraordinaire. Quick, only eight seconds left!

## 1. get pre

No time now! [Do it later](install-pre).

## 2. Create a text file that ends with ".pre"

Use notepad to create a text-file that contains some of these funny looking  {*language*: blah blah :} tag-thingies... like this:

    ## Here is a simple markdown document

    It also contains some dynamically rendered regions, using pre.

    {powershell: 
    get-process | sort  -property WS -descending  | select -first 5
    :}

    Hey -- there's a list of some current processes!!


Save the text above as `Sample.txt.pre`



## 3. run "pre"

Now, from powershell, run the "pre" command.

You'll see that a file called `Sample.txt` has been created, based on `Sample.txt.pre` 

And it was created by evaluating any sections that were embedded in {*language*: :} tags.

It might look something like this:


    ## Here is a simple markdown document

    It also contains some dynamically rendered regions, using pre.

    Handles  NPM(K)    PM(K)      WS(K) VM(M)   CPU(s)     Id ProcessName                                                     
    -------  ------    -----      ----- -----   ------     -- -----------                                                     
       1386     173   168220     140508   613 ...11.72   6040 chrome                                                          
       1645     154   356904     133840  1085 4,206.77   9208 devenv                                                          
       1000     115   244568     119356   834   391.58   2232 devenv                                                          
       1040     115   236604     118040   815   411.72   7500 devenv                                                          
       1277     133   259128     105988   865   491.78   3104 devenv                                                          

    Hey -- there's a list of some current processes!!




## 4. It's not just for powershell... 

In the example above we used a {**powershell**: blah blah :} block, to run interpreted powershell.

But KNOW THIS my friend... 

`pre` is....

**EXTENSIBLE**

You can embed SQL, [NimbleText](http://nimbletext.com/) Expressions.... and any thing else you like, inside a `.pre` file.

You can even embed.... *your* favorite language*!

<small>(Note: embedding your favorite language may require a pull request. Unless it's powershell, SQL or NimbleText expressions.)</small>

## Done

Ok, got it?

Wanna learn more? Read the slightly more verbose [ten MINUTE tutorial](Ten-minute-tutorial) instead.