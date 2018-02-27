:warning: **Note:** the book has been moved to GitBook [here](https://www.gitbook.com/book/stephensmith9/squeak-6-by-example). Please visit GitBook for the latest updates.

## What is Squeak?

Squeak is a modern, open source, full-featured implementation of the Smalltalk programming language and environment. Squeak is highly portable — even its virtual machine is written entirely in Smalltalk, making it easy to debug, analyze, and change. Squeak is the vehicle for a wide range of innovative projects from multimedia applications and educational platforms to commercial web development
environments.

## Who Should Read This Book?

This book presents the various aspects of Squeak, starting with the basics, and proceeding to more advanced topics.

This book will not teach you how to program. The reader should have some familiarity with programming languages. Some background in object-oriented programming would be helpful.

This book will introduce the Squeak programming environment, the language and the associated tools. You will be exposed to common idioms and practices, but the focus is on the technology, not on object-oriented design. Wherever possible, we will show you lots of examples. (We have been inspired by Alec Sharp’s excellent book [_Smalltalk by Example_](http://sdmeta.gforge.inria.fr/FreeBooks/ByExample/).)

There are numerous other books on Smalltalk freely available on the web but none of these focuses specifically on Squeak. See for example: [http://stephane.ducasse.free.fr/FreeBooks.html](http://stephane.ducasse.free.fr/FreeBooks.html).

## A Word of Advice

Do not be frustrated by parts of Smalltalk that you do not immediately understand. You do not have to know everything! Alan Knight [expresses](http://alanknightsblog.blogspot.ca/2011/10/principles-of-oo-design-or-everything-i.html?spref=fb) this principle as follows:

> **Try not to care.** Beginning Smalltalk programmers often have trouble because they think they need to understand all the details of how a thing works before they can use it. This means it takes quite a while before they can master `Transcript show: 'Hello World'`. One of the great leaps in OO is to be able to answer the question “How does this work?” with “I don’t care”.

## An Open Book

This book is an open book in the following senses:

* The content of this book is released under the Creative Commons Attribution-ShareAlike (by-sa) license. In short, you are allowed to freely share and adapt this book, as long as you respect the conditions of the license available at the following URL: [http://creativecommons.org/licenses/by-sa/3.0/](http://creativecommons.org/licenses/by-sa/3.0/).

* This book just describes the core of Squeak. Ideally, we would like to encourage others to contribute chapters on the parts of Squeak that we have not described. If you would like to participate in this effort, please contact us. We would like to see this book grow!

## The Squeak Community

The Squeak community is friendly and active. Here is a short list of resources that you may find useful:

* [squeak.org](http://squeak.org/) is the main website of Squeak

* [wiki.squeak.org/squeak/2983](http://wiki.squeak.org/squeak/2983) is a wiki with up-to-date information about Squeak

* There are several [Squeak Mailing Lists](http://forum.world.st/Squeak-f45487.html) chock full of information. _Squeak - Beginners_ is a good place for newcomers to get started but there is so much to learn that we are all beginners in some aspect of Squeak!

* Squeak developers chat live on [Slack](https://squeak-slack-sign-in.herokuapp.com/)

* [The Weekly Squeak](https://news.squeak.org/) is a blog that reports on news and other events in the Squeak and Smalltalk universe

* [http://planet.squeak.org/](http://planet.squeak.org/) is an RSS aggregator that includes the latest blog entries from developers and others who have an interest in Squeak

* [SqueakSource3](http://ss3.gemtalksystems.com/) is the equivalent of SourceForge or GitHub for Squeak projects

## Examples

We have tried to provide as many examples as possible. In particular, there are many examples that show a fragment of code that can be evaluated. We use the symbol ==> to indicate the result that you obtain when you select an expression and `print it`:

```squeak
3 + 4 ==> 7 "if you select 3 + 4 and 'print it', you will see 7"
```

If you want to try out these code snippets in Squeak, make sure not to include the ==> symbol (and anything after it) when you copy and paste the code.

And finally, if there is something for you to do we will use the :mouse: icon.

:mouse: Go ahead and read the [first chapter](Chapter-1)!

## Acknowledgements (from the original _Squeak by Example_)

We would like to thank Hilaire Fernandes and Serge Stinckwich who allowed us to translate parts of their columns on Smalltalk, and Damien Cassou for contributing the chapter on streams. We also thank Tim Rowledge for the use of the Squeak logo, and Frederica Nierstrasz for the original cover art.

We especially thank Lukas Renggli and Orla Greevy for their comments on drafts of the first release.

We thank the University of Bern, Switzerland, for graciously supporting this open-source project and for hosting the website of this book.

We also thank the Squeak community for their enthusiastic support of this project, and for informing us of the errors found in the first edition of this book. Finally, we thank the team that developed Squeak in the first place for making this amazing development environment available to us.

