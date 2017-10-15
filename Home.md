## Overview
<br />


<br />

## MVC model
PostAd is based on MVC model. For example, the search feature on the site has

<br />

### View
* see _\app\views\posts\index.html.erb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcView%20-%20index.jpg?raw=true "Optional Title") <br />

* Error Messages
Ruby helpers have nifty error messages that can be placed in forms.<br />
Here it is placed under _form.html.erb where it can be included as a partial on other pages.<br />
_app\views\posts\_form.html.erb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/rubyHelperErrorMsgs.jpg?raw=true "Optional Title") <br />


<br />

### Model
For sql queries to the posts table <br />
* see _app\models\post.rb_ <br />
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcModel%20-%20post.jpg?raw=true "Optional Title") <br />

* Validation rules are placed in the Model component of the MVC, for example under _app\models\post.rb_ has the following validation rules
```
validates :title, presence: true, length: {minimum: 4}
```

<br />

### Controller
For actions required to extract data from the Model and provide the info to the View and vice versa
see _app\controllers\posts_controller.rb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/mvcController%20-%20posts.jpg?raw=true "Optional Title") <br />


<br />

## Bootstrap CDN
PostAd utilises Bootstrap CDN version 3.3.7 as defined in _app\views\layouts\application.html.erb_.<br />
The Bootstrap is being used throughout the views pages. Below are examples where the Bootstrap is used.
* _app\views\posts\index.html.erb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/bootstrapPostsIndex.jpg?raw=true "Optional Title") <br />

* _app\views\posts\_form.html.erb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/bootstrapPostsForm.jpg?raw=true "Optional Title") <br />

* _app\views\layouts\application.html.erb_
![Alt text](https://github.com/rozar17/proj2/blob/master/img/bootstrapViewPage.jpg?raw=true "Optional Title") <br />


<br />

## Library
### clearance libraries
Ruby's Clearance library allows the developer to restrict access to pages unless for example the user is logged in. This is an inbuilt clearance helper.<br />
See _app\controllers\posts_controller.rb_ as an example of where the code below is used.
![Alt text](https://github.com/rozar17/proj2/blob/master/img/clearanceBeforeAction.jpg?raw=true "Optional Title") <br />


