"Main" pages could be things like `Preface`, `Forewords`, 'About' pages and so on.  These pages are distinct from chapters in that they are the "meta book." This means that they frame the book in terms of expectations and information around the content creators. 

**Note**: All text-based content in this book uses [markdown](https://daringfireball.net/projects/markdown/) for formatting. Since the book is always published to Leanpub first I generally try to go by the [docs they provide]( https://leanpub.com/help/manual#leanpub-auto-markdown-the-easiest-way-to-format-your-text-for-e-publishing) as a great starting point when wanting to format my content.

1. Add a file to the `manuscript` folder and name it PageName.txt where `PageName` is the name of the item you are adding using proper case for the file name. (i.e. when creating a forward page it would be named `Foreword.txt`)
2. Add a title as the first line using a markdown H1. i.e `# My awesome page title` 
3. Add your content
4. Add your new main page (once finished) to `Book.txt`, `Sample.txt` and `Subset.txt` - the "main" pages are generally found at the beginning of the book. Have a look at [the basic structure of this book] to help you determine where your new page should go.
5. Submit a [Pull Request](https://github.com/nickfloyd/NerdLifeBalance/blob/master/GUIDELINES_FOR_CONTRIBUTING.md#pull-requests)