### Overview
<br />



## MVC model
PostAd is based on MVC model. For example, the search feature on the site has

* View
_see \app\views\posts\index.html.erb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcView%20-%20index.jpg?raw=true "Optional Title") <br />

*     Error Messages 
Ruby helpers have nifty error messages that can be placed in forms.
Here it is placed under _form.html.erb where it can be included as a partial on other pages.
app\views\posts\_form.html.erb
![Alt text](https://github.com/rozar17/proj2/blob/master/img/rubyHelperErrorMsgs.jpg?raw=true "Optional Title") <br />



* Model for
** sql queries to the posts table
_see \app\models\post.rb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcModel%20-%20post.jpg?raw=true "Optional Title") <br />

*     Validation rules are placed in the Model component of the MVC, for example under app\models\post.rb has the following validation rules
```
validates :title, presence: true, length: {minimum: 4}
```


* Controller for actions required to extract data from the Model and provide the info to the View and vice versa
_see \app\controllers\posts_controller.rb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcController%20-%20posts.jpg?raw=true "Optional Title") <br />



## Bootstrap CDN
PostAd utilises Bootstrap CDN version 3.3.7 as defined in app\views\layouts\application.html.erb.
The Bootstrap is being used throughout the views pages. Below are examples where the Bootstrap is used.
* app\views\posts\index.html.erb
![Alt text](https://github.com/rozar17/proj2/blob/master/img/bootstrapPostsIndex.jpg?raw=true "Optional Title") <br />

* app\views\posts\_form.html.erb
![Alt text](https://github.com/rozar17/proj2/blob/master/img/bootstrapPostsForm.jpg?raw=true "Optional Title") <br />

* Pages
![Alt text](https://github.com/rozar17/proj2/blob/master/img/bootstrapViewPage.jpg?raw=true "Optional Title") <br />



## Library
### clearance libraries
Ruby's Clearance library allows the developer to restrict access to pages unless for example the user is logged in. This is an inbuilt clearance helper.
See app\controllers\posts_controller.rb as an example of where the code below is used.
![Alt text](https://github.com/rozar17/proj2/blob/master/img/clearanceBeforeAction.jpg?raw=true "Optional Title") <br />


