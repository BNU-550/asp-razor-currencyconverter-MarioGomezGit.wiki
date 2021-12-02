# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?

   Git is a software for tracking changes in any set of files, usually used for coordinating work among programmers collaboratively developing source code during software development.

2. What is commit, push and pull

   * Commit is used to save changes in a local repository. 
   * Push is used to upload local repository content to a remote repository.
   * Pull requests let everyone know about changes that have been pushed to a branch in a repository.

3. What is clone

   Clone is what happens when a user clones a repository from GitHub to a local machine.

4. What is branching

   Branching splits every developer's code in a repository. It allows each developer to branch out from the original code base and isolate their work from other.

5. What is a pull request

   Pull requests let a developer tell other about changes that have been pushed to a branch.

6. What is an Issue

   Issues are used to focus on important tasks and keep plans up to date simultaneously. 


## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

   Code "minification" is the process of minimizing code to the least possible. It is useful to reduce load times and bandwidth usage that directly improves user experience. 

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

   Bootstrap is one of the most popular CSS frameworks. It is useful to build responsive websites and it has a lot of important libraries. It is also based on a twelve columns grid system.   

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

   It would not be advantageous to build my own user registration/login system from scratch because already Microsoft offers one that is secure and responsive. A system that already offers this functionality is Azure.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

   int? is a short term for Nullable<int> which allows a variable (in this case an integer) to have null values.

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 

   * **Models** are the representation of the data being posted to the Controller.
   * **Views** are used to display data using the model class object.
   * **Controllers** are responsible for controlling the way that a user interacts with the application.
   
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?

   The business login predominantly reside at the Models.

c) Can you use C# code in your Views? (yes/no – and then explain)

   We can use C# code in Views because they run scripts within HTML (for example Visual Basic or C# as mentioned).

d) Explain the MVVM design pattern used by Razor Pages

   MVVM (Movel-View-ViewModel) is a structural design pattern that separates the User Interface from the core login part of the application. Instead of having Controllers this design allows the Views and the Models to communicate directly with the ViewModel through a binder.