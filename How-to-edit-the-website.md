The IML website is written in simple HTML and CSS code. All files can be modifed with a simple text editor and the website is served directly from [this GitHub repository](https://github.com/imanlab/imanlab.github.io), so when a new version is pushed to the `master` branch of the remote repository the site is automatically updated to show it.

To know how to edit it please read this short chapter (How to edit the website). All the other chapters are not strictly required, but provide further details which might be useful if you are trying to obtain certain things. The [sections chapter](#sections) contains lots of codes which can be practically copy-pasted to add various elements to a web page.

## HTML and CSS

HTML is a markup language (similar to Markdown, used on GitHub, and, in a sensem to LaTex). It's a code that lets you write the structure and the content of a webpage. HTML by itself only provides the skeleton of the page: the style (spacing, colors, dimensions, fonts etc) are added by CSS.

HTML and CSS are not difficult to learn: [here](https://www.w3schools.com/html/default.asp) and [here](https://www.w3schools.com/css/default.asp) you can find two valid tutorials that should introduce you to most basic concepts of HTMl and CSS respectively.  
Note that you don't have to follow the full tutorials since most of the code for the website is already written and even your personal page can be assembled just by copy-pasting some blocks of code which you will just fill with your content. Still, to avoid errors and problems, a basic understanding of at least HTML is really useful (you can use the tutorial as a reference and look up just the parts that you need along the way).  

## Modifying a page

1. Clone the repository to your local machine (i.e. `git clone ssh://git@github.com/imanlab/imanlab.github.io`)
2. Access the folder in a terminal (i.e. `cd imanlab.gihub.io`)
3. Start a local webserver (i.e. `python3 local_webserver.py`)
4. You should see a link in the output (usually `http://0.0.0.0:8000/`). Copy and paste it in your browser. You should see the website. If you get an error try changing the port number (should be greater than 1024) with `python3 local_webserver.py PORT_NUMBER`.
5. This is **not** the actual website, but a copy that is based on the files cloned on your machine, so don't worry: nobody will see your edits and you can always delete them and start over again if you encounter any problem.
6. Leave the browser and terminal open and open the file(s) you want to edit in a text editor of your choice.
7. Change what you want, then save, go to the browser and reload: you should see the effect of your edits.
8. Once you are satisfied with your changes commit them and push your commits to the `master` branch.
9. Visit the actual website and verify that your changes are visible and working correctly.

## Creating a new page

The procedure is exactly the same as modifying an existing page, but you should replace step 7 with the follwing:

1. Copy the file `/00_page_template.html` to the directory where you want it and rename it as you desire (keeping the extension `.html`).
2. If you want to create a new personal page use the `/team/00_personal_page_template.html` file instead.
3. Open it in a text editor of your choice, change the `<title>` tag and insert the content in place of `<!--CONTENT GOES HERE-->`.

The previous and following steps are exactly the same as those defined in the "Modifying a page" section.

Don't forget to add the new person to the `/team/index.html` page.

# Resources

These pages contain some useful additional resources:

- [General page structure](General-General-file-structure): the main structure all pages are based on, what does it mean and how to interact with it.
- [Styling](Styling): insights regarding the styling of the website and how to change the main colors and fonts.
- [Icons](Icons): how to use the icons that you might have seen in various places in the website.
- [Components](Components): a list of useful snippets of code that are ready to be used just by copy-pasting them in the main content of any page. There are various components with different purposes, from text to image galleries to publication lists.