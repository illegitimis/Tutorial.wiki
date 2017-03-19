# HTML and CSS Basics

[Web Essentials 2013](http://vswebessentials.com/) has a Surround with tag... feature (**Alt+Shift+W**) that is more fluid than the built-in Surround with.

overriding input buttons, default is text `input[type=submit] {width: auto;}`

overriding input tags `input[type=text], input[type=password], textarea {width: 150px;}`

by default a label is inline, this will move to the row below `label {display: block;}`

images inside sidebar div `#sidebar img {max-width: 50px;}`, instead provide a class for the small images `.headshot {max-width: 50px;}`

active list items under menu are bold `.menu li {list-style-type: none;} .menu li.active {font-weight: bold;}`

**the box model (todo)**

create a sidebar and a wrapper div over main and footer

    #sidebar {margin: 0; position: fixed; overflow: hidden; height:100%; width: 200px; left:0;}
    #wrapper {margin: 0 0 0 200px;}
    #footer {bottom: 0; width: 100%;}


[[(Go Back to Main) Building a Web App with ASP.NET Core, MVC 6, EF Core, and Angular|Building a Web App with ASP.NET Core, MVC 6, EF Core, and Angular]]