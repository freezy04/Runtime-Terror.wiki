# Welcome to the Runtime-Terror wiki!

# *Packages are listed below in a hierarchical fashion and package is further explained*

**Package Description**

So far our App consists of 1 package, with its own specific task.Here is the package that our app have:  

   * com.example.mobidoc("activities")
   * com.example.mobidoc("Utilities")
 
# Class Summary
Classes within each package are in bold with short description:

* com.example.mobidoc("activities"):**Login_activity,Register,No_Internet,Dashboard,MainActivity** 
* com.example.mobidoc("Utilities"): **UserUtilities**


# Design Pattern
For this project, we have decide to use the **MVVM Design Pattern**

#### What is MVVM?

- MVVM is a structural design pattern. Imagine that you have two views with a different layout that need to be populated with data from the same model class. MVVM allows us to use data from single model class and represent it in different ways to populate a view.

##### Models
- These hold the app data. These are the structs and classes that we have created to hold the data we receive from a REST API or from some other data source.

##### Views
- These display UI elements on the screen. These are usually classes that subclass UIView and use UIKit.

##### View Models
- These classes are where we take the information from the model classes and transform them into values that can be displayed in a particular view.

##### How do I use this?	
- Use this pattern to transform data from a model class to a representation that works for a different view. For example, we can use a view model to transform a String to an NSAttributedString or a Date into a formatted String.
This pattern is similar to MVC, which is perhaps why it is relatively simple to add it to an MVC codebase. All we need to do is simply add our view model classes to the existing codebase and use them to represent the data as we need it. This does minimize the role of the View Controller, which helps lift some weight off our View Controller classes. We too can avoid ‘Massive View Controller’.
##### Advantages
- 	MVVM facilitates easier parallel development of a UI and the building blocks that power it.
-	MVVM abstracts the View and thus reduces the quantity of business logic (or glue) required in the code behind it.
-	The ViewModel can be easier to unit test than in the case of event-driven code.
-	The ViewModel (being more Model than View) can be tested without concerns of UI automation and interaction.

##### Disadvantages
-	For simpler UIs, MVVM can be overkill.
-	While data bindings can be declarative and nice to work with, they can be harder to debug than imperative code where we simply set breakpoints.
-	Data bindings in nontrivial applications can create a lot of bookkeeping. We also don’t want to end up in a situation where bindings are heavier than the objects being bound to.
-	In larger applications, it can be more difficult to design the ViewModel up front to get the necessary amount of generalization.



       