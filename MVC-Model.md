## MVC model
PostAd is based on MVC model. <br />
I will base my example below on the search feature on the site.<br /><br />



### Views
The Views communicates to the Controllers. <br />
Below are two examples where it does that.

* Views components
This is an example where components are used and their properties are set. <br />
The code below was extracted from the project _\app\views\posts\index.html.erb_. <br />
Here we have a submit button with its properties set such as it's label, name not to show on search bar and its bootstrap look and feel properties. <br />
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcView%20-%20index.jpg?raw=true "Optional Title") <br />

* Error Messages
Ruby helpers have nifty error messages that can be placed in forms (views). <br />
The example below was extracted from _app\views\posts\_form.html.erb_ which is a partial. <br />
Partials are pages which are used by other pages in Views. <br />
They are defined with an "_" at the start of their filename. <br />
![Alt text](https://github.com/rozar17/proj2/blob/master/img/rubyHelperErrorMsgs.jpg?raw=true "Optional Title") <br /><br />



### Models
The Models communicates to the Database and the Controllers. <br />

#### Queries the database
Below's example is from the Post model. <br /><br />
The code is a method defined which queries the database. <br />
It was extracted from the project under the filename _app\models\post.rb_. <br />
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcModel%20-%20post.jpg?raw=true "Optional Title") <br /><br />

#### Performs validation rules
In Ruby on Rails, the validation rules are placed in the Model component of the MVC. <br />
Below's example was extracted from the project under the filename _app\models\post.rb_.
```
validates :title, presence: true, length: {minimum: 4}
```
<br /><br />



### Controllers
For actions to extract data from the Models and provide the info to the Views and vice versa, below is an example.
In this example:
* The variable @posts is defined
* Post is the model name followed by methods used to extract data from the model
* The defined variable @posts is then utilised by Views pages.

<br />
The code below was extracted from _app\controllers\posts_controller.rb_.
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcController%20-%20posts.jpg?raw=true "Optional Title") <br /><br />