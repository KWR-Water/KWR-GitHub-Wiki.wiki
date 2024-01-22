This article describes how to use GitHub for version controlling your code. To be able to work with GitHub, first a repository needs to be created in GitHub. For this, send an e-mail to **Marijn.van.Eupen@kwrwater.nl** or **Mark.Morley@kwrwater.nl**. After the repository has been created and you have been added as Contributor (you need to be a Basic member for this), perform the following steps:

**Before you start:** Make sure git is installed on your local machine. If not, go to https://git-scm.com/download/win and download and install the 64-bit installer. After that git will be available from a **new** command prompt.

1. On you local machine create a folder where you want to store you Git projects (if you don't have one already). We shall assume this folder is D:\GitProjects.

2. Open a command prompt and navigate to the GitProjects folder:


```
d:
cd GitProjects
```

3. In a browser navigate to GitHub and copy the url of your projects repository:

![image.png](/.attachments/image-728a420d-71d1-48f9-b156-44865be0de45.png)

4. In the command prompt enter the command:

`git clone https://KWRWater@dev.azure.com/KWRWater/<Your project>/_git/<Your project>`

where you paste the url you just copied in Step 3. This should create a folder just below GitProjects with the name of you project. This folder contains a .git subfolder only. 

5. Copy your code in the folder that has been created in Step 4 (so the folder where the .git folder resides, **not** the .git folder itself).

6. Add the code to git:


```
cd <Your project> 
git add .
```
 

7. Commit your code:

`git commit -m "initial load"` 

where you can enter any comment between the quotes.

8. Push the code to GitHub:

`git push` 

The code is now visible in GitHub under 'Repos' in your project. For example:

![image.png](/.attachments/image-5b453272-40aa-4fd0-bd38-887c7a9a62aa.png)

If you want to make changes to your code, you make the changes locally in the subfolder of the GitProjects folder (using your favorite IDE). You can perform Step 6 to 8 to push new code to GitHub. **Give a clear comment in your commit**, so that others know what the changes were about. The complete history will be saved in GitHub and returning to or comparing with a previous version is possible. 

**Remark 1:** If you work together with other people on the same code, it is sometimes useful to create branches that hold code that is different from the main branch (called: forking). A useful program to handle forking and also other git operations is Fork: 

https://git-fork.com/

Although it looks like you have to pay for it, it is actually (still) free. The flow in Fork is to:

1. First stage your changes
2. Then commit your changes (add comment)
3. And then push to any branch you want.

![image.png](/.attachments/image-d9943245-2ee6-432a-9de1-fda0c32e4ece.png)

You can also compare branches and merge them with the main branch when the branch is stable and general enough for the main branch.

**Remark 2:** If you want to put files in your local project folder, which you do not want to be pushed to GitHub (e.g. password files), you can add a file called '.gitignore' to the local project folder. In this text-file just write the names of files and folders you do not want to be pushed to GitHub, separated by a new line. Git recognizes this file and ignores the files and folders you **mention.**