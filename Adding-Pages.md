The first file to look at is in "_layouts/default.html". This is basically the starting point for the entire site, and all content is plugged into this basic template.

So far there are two pages: home and contact-us. You can see where there are sections that check if the page the user is on is one of those two, then render something different. We'll just add another section like that called "promotions"

So that is the "where", next is the "how". At the top level you'll see the two files "index.md" and "contact-us.md", and all that they have is a few lines at the top and maybe some commented out text. You'll want to create a new file similar to these called "promotions.md" and copy the same block of text from the other pages into this one, with "pagename: promotions"

Next you can create the promotions.html page in the same folder where contact-us.html is at. This is where all the text and whatnot will go.

Back in the "default.html" file in that section "promotions" that was added earlier you can link to the promotions.html page which will tell the site how to link up and display the new page.
