When using the Leiningen template, sample tests are generated along with a test runner that utilizes [Doo](https://github.com/bensu/doo). To run them using Node, for example, you would execute the following:

```sh
$ lein new cljs-lambda my-lambda-project
$ cd my-lambda-project
$ lein doo node my-lambda-project-test once
```

For further help running CLJS tests, see the [Doo](https://github.com/bensu/doo) documentation.