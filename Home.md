# Welcome to the tagns wiki!

this is very small script so this page is also small
here you can see the syntax of the PHP script to add the tags and the tagns file syntax

## tagns setup
just upload the script

## creating the tagns codefile
you need to create file that ends in **.tagns** for example: test.tagns, hi.tagns, etc...
the syntax is pretty simple:
`tag=css data`
tag = the final html tag (for example: test)
css data = the css code for the tag (for example: color: gold;)
so our line will be like: `test=color: gold;`

### want more than 1 tag in file?
do this:
`test=color: gold;\n
another=color:green;`
replace \n with the return key to define another tag (\n is the tag defenition seperator)

## PHP code
well this is easy
you need the .tagns file and the tagns.php in the same dir
php code: 
`
<?php
    include("tagns.php");
    tagns("test.tagns");
?>
`
where test.tagns is your .tagns file

## HTML effect
where you executed the script there will be: `<tagns src="test.tagns"><style>...</style></tagns>`
it is totally fine!

## hello tagns!
this is hello world tag for example
hello.tagns:
`helloworld=color: gold; background-color: green;`

index.php
`<?php include("tagns.php"); tagns("hello.tagns"); ?><helloworld>hi I am in the hello world tag</helloworld>`

## live examples
in [my site](http://itaysharon.esy.es) I used some custom tags (\<shadow>,\<new>,\<rainbow>) you can download this file / copy them (the .tagns files)

# enjoy creating tags!