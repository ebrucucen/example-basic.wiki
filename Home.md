Welcome to the example-basic wiki!

basics:
1. go to work directory 
>cd /Users/ebru/work
2. clone as newrepo remote to your local
>git clone https://github.com/olala/project.git newrepo    

Errors: 
1.If you have already newrepo directory with initialised [has already ran git init and created a hidden .git folder] we need to move the first configuration and reset the head so it will start over]
>cd work 
>mvdir newrepo/.git .
>rm -rf newrepo 
>git reset --hard HEAD

3. check your remote 
>git remote -v

4. add the files 
>git add .

5. add them to staging
>git commit -m "comment"

6. check the status
>git status

7. if you are happy push your origin to master:
>git push newrepo master



