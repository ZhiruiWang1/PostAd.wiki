## MVC model
PostAd is based on MVC model. <br />
I will base my example below on the search feature on the site.<br /><br />



### Views
The Views communicates to the Controllers. <br />
Below are two examples where it does that.

* Views components <br />
  This is an example where components are used and their properties are set. <br />
  The code below was extracted from the project _\app\views\posts\index.html.erb_. <br />
  Here we have a submit button with its properties set such as it's label, name not to show on search bar and its bootstrap look and feel properties. <br />
  <img src="https://github.com/rozar17/proj2/blob/master/img/mvcView%20-%20index.jpg"/> <br />


* Error Messages <br />
  Ruby helpers have nifty error messages that can be placed in forms (views). <br />
  The example below was extracted from _app\views\posts\_form.html.erb_ which is a partial. <br />
  Partials are pages which are used by other pages in Views. <br />
  They are defined with an "_" at the start of their filename. <br />
  <img src="https://github.com/rozar17/proj2/blob/master/img/rubyHelperErrorMsgs.jpg"/> <br /><br />



### Models
The Models communicates to the Database and the Controllers. <br />

* Queries the database <br />
  Below's example is from the Post model. <br /><br />
  The code is a method defined which queries the database. <br />
  It was extracted from the project under the filename _app\models\post.rb_. <br />
  <img src="https://github.com/rozar17/proj2/blob/master/img/mvcModel%20-%20post.jpg"/> <br /><br />


* Performs validation rules <br />
  In Ruby on Rails, the validation rules are placed in the Model component of the MVC. <br />
  Below's example was extracted from the project under the filename _app\models\post.rb_.
   ```
   validates :title, presence: true, length: {minimum: 4}
   ```
<br /><br />

* Active Record Associations
  PostAd uses the following active record associations to link the models together.

  * app\models\user.rb
    ```
    has_many :posts
    has_many :comments
    ```
<br />


  * app\models\post.rb
    ```
    belongs_to :user, optional: true
    has_many :comments
    ```
<br />


  * app\models\comment.rb
    ```
    belongs_to :post
    belongs_to :user, optional: true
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
![Alt text](
<img src="https://github.com/rozar17/proj2/blob/master/img/mvcController%20-%20posts.jpg"/> <br /><br />
