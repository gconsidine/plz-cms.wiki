**plz-cms** is a configurable CMS and e-commerce library intended to be used to expedite the development of a project within the context of your favorite Node.js framework.  Oftentimes it's just a wrapper for well-made projects within the community that aims to expose a consistent (if not slightly unconventional) interface through them.

When **plz-cms** is included in a project, it requires a configuration object to get started.  This will include information about which components you'll include, the database(s) you'll be using, email account(s), and optionally other values that will adjust how users, blogs, etc. are stored.

The API is partially inspired by the readability of APIs for BDD libraries.  Conventionally, objects are nouns.  In the case of this project, there is a single parent object `plz` and it contains verb categories like `create`, `get`, etc.  Properties of these verb categories are finally actions, the methods, that perform a given task.

In putting everything together you have a readable (albeit silly) API.  Now you can tell your application to please get a user like, "`plz.get.user()`".  This has the other advantage (if the previous thing can even be considered a true advantage) of making the API searchable by verb category.  If you've ever wondered, "What can I `create` with this library?", since **plz-cms** has a limited set of verb categories, you'll be able to quickly discover that you can `create`, users, pages, posts, etc.

### Heads Up

This project is still in the very early stages of development.  Development is planned in vertical slices starting with Core, then Admin, then Author, and on down the list.  Realistically, it won't be very useful until Author, and the components that come before it, are complete.  This documentation is also a work in progress.

### Configuration

* [Overview](Configuration)

### Components

* [Core](Core)
* [Admin](Admin)
* [Author](Author)
* [Merchant](Merchant)
* [Socialite](Socialite)
* [Scout](Scout)

### Guides

* [Getting Started](GettingStarted)

### Examples

* [Link to Example Project](link-to-example-project)

### Development

* [Building](GettingStarted)
* [Testing](Testing)
* [Contributing](Contributing)
* [Style Guide](StyleGuide)
* [Changelog](Changelog)
* [Road Map](RoadMap)

### License

The MIT License (MIT)

Copyright (c) 2014-2015 Greg Considine <greg@caprahorn.com>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.