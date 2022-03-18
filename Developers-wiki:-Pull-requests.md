# Pull requests
**mmg** is an open source project so your contributions are welcome. You can help us to improve the **mmg** applications through:
  * bug fixes
  * features development.

The steps to contribute to the **mmg** project are detailed in the next paragraphs.

## I/ Read carefully and agree the following paragraph 
To see your work included in the project, please:

  * agree and fill the [mmg-platform-corporate-contributor-assignment-agreement](https://gist.github.com/Algiane/7a2de89868fc17599e4a98a1b3c22fd7#mmg-platform-corporate-contributor-assignment-agreement-v10) if the intellectual property of the contributed code belongs to your employer or the [mmg-platform-individual-contributor-assignment-agreement](https://gist.github.com/Algiane/7a2de89868fc17599e4a98a1b3c22fd7#mmg-platform-individual-contributor-assignment-agreement-v10) if it belongs to you;

  * ask first before implementing any features;
  * do not perform code refactoring;
  * adopt our coding conventions:
    * use our indentation convention (2 spaces instead of tabulations);
    * do not add non significant white spaces (trailing white spaces or white spaces on blank line);
    * try to modify only things relevant with your PR (do not indent an entire file, even if needed, for example);
    * write accurate **Doxygen** comments (see for example the documentation of the [API_functions.c](https://raw.githubusercontent.com/MmgTools/mmg/master/src/common/API_functions.c) file);
    * write accurate commit messages;
    * run the continuous integration test before opening any pull request.
  * agree to license your work under the [GNU Lesser General Public License](https://raw.githubusercontent.com/MmgTools/mmg/master/LICENSE).

## II/ Software contribution
To contribute to the **mmg** software:
  * 1. fork the project on [GitHub](github.com) and clone your fork:  
```Shell
git clone https://github.com/<username>/mmg
```
  * 2. checkout the **develop** branch and assign the original **mmg** repository to a remote named upstream:  
```Shell
git checkout develop  
git remote add upstream https://github.com/MmgTools/mmg
```
  * 3. get the last changes from branch develop of the upstream in your own develop branch:
```Shell
git checkout develop  
git pull upstream develop
```
  * 4. create a new branch to develop your feature:
```Shell
git checkout -b myFeature
```
  * 5. merge the upstream develop branch into your feature branch:
```Shell
git merge develop
```
  * 6. if you want, you can push your feature branch up to your repository:  
```Shell
git push origin myfeature
```
  * 7. contribute to the code. Don't forget to regularly merge the upstream develop branch into your feature branch:  
`git pull upstream develop`
 to avoid painful merge after huge modifications;
  * 8. open a [pull request](https://github.com/MmgTools/mmg/pulls) with title and detailed description.