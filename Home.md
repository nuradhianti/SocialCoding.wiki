This repository is intended for e-Health student lab of Introduction to Github and Git. We aim to simulate the usage of a version control system when working in teams. The lab activity is a work in a group of three.

In the repository, you will find a template code for skin lesion feature extraction from an image that you have to complete. There are three parts that have to be added: hair removal, lesion segmentation, and feature extraction. Each member of the team will work on different parts of the code independently.

The workflow of the activity is as following.
1. Fork this repository into your github account (main member)
2. Fork the repository from the main member into your github account (other members)
3. Clone the repository in your account to your local machine<br />
`git clone [your repository url]`<br />
4. Modify your part of the code in a branch and make commits<br />
`git add .`<br />
`git commit -m '[Your commit message]'`<br />
5. Merge commits in the branch to the master branch<br />
`git checkout master`<br />
`git merge [branch name]`<br />
6. Push changes from your local machine to your github account
`git push origin master`<br />
7. Make pull request to the repository of the main member. Conflict will arise, solve it.
8. Update readme file to have a simple complete pipeline
9. Make pull request to the original repository