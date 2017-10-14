### Overview
<br />

### PostAd is based on an MVC model
For example, the search feature on the site has:
* A Form tag for Search, using GET method <br />
  _see \app\views\posts\index.html.erb_
* A database lookup defined in a method to search the Post table <br />
   _see \app\models\post.rb_
* An action defined under index method to interact between the view and the model. <br />
   _see \app\controllers\posts_controller.rb_
