Link to the blog: https://code.tutsplus.com/tutorials/quick-tip-how-to-work-with-github-and-multiple-accounts--net-22574
***
After configuring the ~/.ssh/config file, <br/>
you can switch pushing to different remote by doing the following in the root directory of your project <br/>
<br/>
**$git remote add origin USER@HOST_NAME:REPO/PROJECT/XXX.git** <br/>
then you can try<br/>
**$git push origin master** <br/>
or what ever git commands to do the testing <br/>
<br/>
***
Formate of the profiles in the  ~/.ssh/config file <br/>
#Default GitHub<br/>
Host github.com<br/>
HostName github.com<br/>
  User git<br/>
  IdentityFile ~/.ssh/id_rsa<br/>