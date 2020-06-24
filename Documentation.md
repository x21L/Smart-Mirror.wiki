# Smart-Mirror Journey
This section is about the actual programming of the mirror.

How we came from this

![Mockup](https://github.com/x21L/Smart-Mirror/blob/master/mockups/Template_Mockup.png)

to this:

![Home](https://github.com/x21L/Smart-Mirror/blob/master/documentation/images/home.png)

## Technology Stack
Since you are browsing Github and have found our project you must be at least a little bit nerdy. We want to get off with the most interesting first: Which technologies did we use to develop this application? 

### Languages

![Languages](https://github.com/x21L/Smart-Mirror/blob/master/documentation/images/lang.png)

* **Java 14** Nearlly everything is written in pure Java.
* **HTML** This part does come from some widgets. Those are basically small websites, since they can easily get updated and look very well.
* **CSS** Those very small part does come from JavaFX. We did some minor adjustments for user errors at the input.

We have two different kinds of technologies. On one hand we have software systems, those are actual libraries we have used for this project. On the other hand we have the way of working. Sounds fancy right? But what does this actually mean? Those tools and technologies made our development pipeline easier and more comfortable.


### Software Systems
The is to just take a look at out our Maven dependencies. The in my opinion coolest ones are listed below, with additional links do get you started. If you are more interested:

![Dependecies](https://github.com/x21L/Smart-Mirror/blob/master/documentation/images/dept.png)

* [TilesFX](https://github.com/HanSolo/tilesfx)
* [H2 Databse](https://www.h2database.com/html/main.html)
* [Amazon Polly](https://aws.amazon.com/polly/)

### Way of working
To support our development we have to use some professional tools. As you might have guessed we are using Git and Github as a version controls system. It did cost us a lot of nerves at the beginning but in the end, the struggles were worthwhile. We used three branches, one for the GUI, one was the database, and of course one master.

As our integrated development environment, we have used Eclipse. As a build system and for dependency management we went with Apache Maven.

Last but not least some project management. It is a must for bigger projects with multiple people. We made a [Kanban board](https://en.wikipedia.org/wiki/Kanban_board) on Github to keep track of the current tasks and errors.

Since we do not have any clients paying or setting up very special requirements which need a lot of planning we used [Extreme Programming](https://en.wikipedia.org/wiki/Extreme_programming) as software methodology.

We did not forget about the architecture of our project. We have opted on the [Model-view-controller MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) pattern. Just take a look at our project structure:

![Workspace](https://github.com/x21L/Smart-Mirror/blob/master/documentation/images/workspace.png)

#### TL;DR
* [Github](https://github.com/)
* [Eclipse](https://www.eclipse.org/)
* [Kanban](https://en.wikipedia.org/wiki/Kanban_board)
* [Extreme Programming](https://en.wikipedia.org/wiki/Extreme_programming)
* [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)

## How we made it
This part will be split up like our branches :wink:
### GUI
We are going to start with the user interface. As already mentioned we used openJavaFX 14 to have a good looking GUI. Since we have also used the Scene Builder we are working with fxml files. Which defines our view components, like buttons, and so on. For every fxml file, we have our own conrtoller. The controller takes care of the changes and also initialises the different components. 

---
**NOTE:** The fxml files are stored in the resources directory. In case you have wondered earlier that we do not have a view package since we said we were using MVC. The view directory is in the resources directory, since they are not Java files and Maven looks for them in this directory. 

---
We have two different views and therefore two controllers and two fxml files.

1. `MainUI.fxml` and `MainController.java`
2. `CreateUserUI.fxml` and `SettingsUI.java`

We defined everything possible in pure fxml. For example the `onAction` of the buttons. So you just have simple methods in your class like this one: 

~~~java
@FXML
void cancel() {
	Stage stage = (Stage) pane.getScene().getWindow();
	stage.close();
	openMain();
}
~~~

The @FXML annotation is very important, it basically enables the "function" of the method.



### Database

### Face Recognition
