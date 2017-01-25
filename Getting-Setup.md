### First things first
Let's set up your Git username and email
 1. You can check your current settings anytime with the following:

      ```
      git config --global -l
      ```

 2. Update your username:

      ```
      git config --global user.name "Enter User Name"
      ```

 3. Update your email:

      ```
      git config --global user.email youremail@email.com
      ```

 4. Confirm settings:

      ```
      git config --global -l
      ```

### Fork the project repo:
 - Create a form by clicking the Fork icon. Copy it to your own account. This will copy the project repo into your account.
 - You will be redirected to YOUR new forked repo. You should see `your-userid/fishFeeder`. This is your **origin** and lives on git's cloud server.

### Clone Your Fork Into Local Machine
 1. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
 2. Copy the **HTTPS** or **SSH** clone URL from your forked repo.
 3. On the command line, `cd` to wherever you want the create the source code directory. 
 4. Clone the forked repo onto your hard drive:

      ```
      git clone git@github.com:userid/fishFood.git
      ```

 5. You will now have a cloned copy of your forked repo (**origin**)

### Create upstream 
 1. Still in command line, add a reference to the original project repo:

      ```
      git remote add upstream git@github.com:CS4398/fishFeeder.git
      ```

 2. Check the remote:

      ```
      git remote -v
      ```

    You should see something like:
      ```
      origin git@github.com:userid/fishFeeder.git (fetch)
      origin git@github.com:userid/fishFeeder.git (push)
      upstream git@github.com:CS4398/fishFeeder.git (fetch)
      upstream git@github.com:CS4398/fishFeeder.git (push)
      ```

 3. Make sure `origin` is you and `upstream` is CS4398. Yay!

[Staying In Sync >>](https://github.com/CS4398/fishFeeder/wiki/Staying-in-sync)