Welcome to the wikitests wiki!

Image in wiki repository:

[[/images/ellipse.png|Ellipse]]

Image in code repository:

[[https://github.com/alejandrobodas/wikitests/blob/master/wikiimages/ellipse.png|alt=ellipse]]

File in wiki repository:

[Equations](files/equation.pdf "Equations.")

Visit this wiki to learn about [future developments](https://github.com/alejandrobodas/wikitests/wiki/Future-developments)

# Contributing to the Wiki repository

Create branch: git branch issue1

Switch to branch: git checkout issue1

Make changes.

Commit changes: git commit -a -m 'Added section [issue 1]'

Fake pull request: git request-pull -p  master ./

git push --set-upstream origin issue1

git checkout master

git merge -m "Merge issue1." issue1
