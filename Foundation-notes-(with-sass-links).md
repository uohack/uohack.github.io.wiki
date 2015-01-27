### Important links

* [sass install](http://sass-lang.com/install)
* [sass basics](http://sass-lang.com/guide)
* [installing foundation with sass](http://foundation.zurb.com/docs/sass.html)
* [getting started with sass](http://alistapart.com/article/getting-started-with-sass)
* [bit on scss vs. sass](http://thesassway.com/editorial/sass-vs-scss-which-syntax-is-better)

### Here's what I had to do on my Mac, running Mavericks to get everything to work properly.

If you get lost, I was following along with the [Foundation documentation](http://foundation.zurb.com/docs/sass.html).

* Make sure Git, NodeJS and Ruby are installed.
  * I already had Git and Ruby installed. 
  * To install NodeJS I did `brew install node` and then updated npm. When I installed NodeJS it suggested I update npm with `npm install -g npm@latest`.
* Then `npm install -g bower grunt-cli` to install [Bower](http://bower.io/) (a popular package manager) and [grunt-cli](https://www.npmjs.com/package/grunt-cli) (task manager command line tools).
* `gem install foundation`
* `gem install compass` - More on [Compass](http://compass-style.org/).
* `foundation new PROJECT_NAME`
* `cd PROJECT_NAME`
* `bundle` - Only need to do this once per project.
* `bundle exec compass watch` - This will process the sass into css, create a new directory and CSS file.
* Open up your index file in PROJECT_NAME and it should work.

As long as the watch is running the CSS will update.