To contribute content here, it is not necessary to set up the setup locally.  
  The local setup in the ReadMe.md is mainly there to immediately display the changes as they would look in "real".
 
Of course you can also work locally without the Jekyll setup, but
it is also very easy to create content directly in GitHub.

First fork the repository and create a branch if necessary.
In your repository, click on "Create file" and then on "add a new file".

If your content folder does not yet exist, write your folder name and add a "/" to the end, as seen [here](https://github.community/t/add-a-folder/2304).  
Name your first file "index.md". This will be the starting point for this type of content.  
The best way to start is to copy the index.md file from other, already existing content, for example [this one.](https://github.com/marianfoo/UI5-Best-Practice/blob/improve-readme/docs/i18n/index.md)

From here on you can simply use GitHub directly or your favourite Markdown editor.  
We use [kramdown](https://kramdown.gettalong.org/) as a parser.

If you want to insert images, create a subfolder with the name "img" in your folder and use this snippet to insert them.

```markdown
| ![i18n Simple Example EN File](img/i18n_en_simple.png) |
| :--:  |
| *i18n Simple Example EN File* |
```


