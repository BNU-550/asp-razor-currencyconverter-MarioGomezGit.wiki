# LogBook1 (AS.NET Web Applications)

## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough.

https://github.com/BNU-550/asp-razor-currencyconverter-MarioGomezGit/tree/master/RazorCurrencyConverter

[[https://github.com/BNU-550/asp-razor-currencyconverter-MarioGomezGit/blob/main/home.PNG]]
[[https://github.com/BNU-550/asp-razor-currencyconverter-MarioGomezGit/blob/main/registername.PNG]]

## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages. You may hard-code the exchange rate into the script.

https://github.com/BNU-550/asp-razor-currencyconverter-MarioGomezGit/tree/master/RazorCurrencyConverter

[[https://github.com/BNU-550/asp-razor-currencyconverter-MarioGomezGit/blob/master/screenshots/indexconverter.PNG]]
[[https://github.com/BNU-550/asp-razor-currencyconverter-MarioGomezGit/blob/master/screenshots/converter.PNG]]

## Question 3 (2 marks)

**Explain the difference between client-side code and server-side code.**

Client Side code is downloaded and executed by the clients machine while Server Side code is executed on a server. 

Client Side Technologies create application interfaces. HTML provides the ability to navigate between pages and it allows us to capture data via forms. CSS gives us a infinite amount of options to customize our pages design.

A few Server Side Technologies are ASP, PHP, Python. These languages allows the developer to connect to databases and generate dynamic web pages.  

## Question 4 (2 marks)

**What is the purpose of a database in a web application?**

A database is important to store records in tables. Web applications are able to interact with those records, for example, create, read, update and delete data or tables.

## Question 5 (4 marks)

**Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)**

ASP.NET Web Forms is an old technology (first release in 2002) from Microsoft that will be obsolete in the future. Web forms is a web application framework and it is a model to Microsoft's ASP.NET. Web forms work with any programming language that supports CLR such as C# or Visual Basic. 
Razor Pages is a more recent ASP.NET model that (first release in 2011). In summary Razor pages is the natural successor to Web Forms.

ASP.NET Web Forms:

       Advantages: 
             * Drag and Drop controls are available;
             * Automatically generates HTML and JavaScript for the developer;
             * It was the first ASP.NET model so most senior developers are used to work with this model.

       Disadvantages:
             * Auto-generated HTML content doesn't allow full control to the developers;
             * Some developers require third party controls in their applications;
             * HTML ID Management is compromised and it makes difficult to use client side languages (ex: Jquery).

ASP.NET Razor Pages:

        Advantages:
             * Organized code behind every page;
             * Allows developers to build the same applications from Web Forms in less time;
             * Complete control over HTML and URL's.

        Disadvantages:
             * Managing self-contained pages can be difficult;
             * By default, it creates an extremely basic Razor Page that requires modification;
             * Performing different actions form a single page requires the use of a handler.

**References:**

https://anarsolutions.com/razor-pages-vs-mvc-which-one-is-better-for-your-project/

https://code-desk.com/web-development/pros-and-cons-of-asp-net-web-forms-and-asp-net-mvc.html
