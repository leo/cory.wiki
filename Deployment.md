If you're using a version of cory that's higher or equal to `0.3.0`, you'll be able to enjoy its built-in `deploy` functionality. This command makes it very easy to deploy your site to [GitHub Pages](https://pages.github.com) by copying the content of your `outputDir` into the `gh-branch`, committing it, and finally pushing it to GitHub.

To get started with this new functionality, simply follow those steps:

1. [Create a new branch](https://github.com/blog/1377-create-and-delete-branches) called `gh-pages` and make sure it's available on your machine
2. Make sure that the branch containing your site's code (usually `master`) is your [default branch](https://help.github.com/articles/setting-the-default-branch/)
3. Switch to the main branch on your machine: `git checkout master`
4. Run `cory deploy`

You're finished! :loudspeaker: :turtle:

--

Running the command will do the things explained on top of this page. After it's finished, your site will be available on the URL that is located in your repo's Settings under "GitHub Pages".

**Important:** Cory doesn't yet support user or organization sites - only project sites. Support for those will be added soon.