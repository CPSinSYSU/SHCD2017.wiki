# Workflow

This page shows you how to commit your assignment works into this repository.

## 1. Fork

Firstly you need fork the repository to get your own copy one in which you are authorized to push some commits.

Simply click the upper right `fork` button, then you can see your mirror repo in your profile.

For more detailed information, refer to [Fork A Repo - User Documentation - GitHub Help](https://help.github.com/articles/fork-a-repo/).

## 2. Commit your Works

### 2.1 Clone your Fork

```bash
# In your workspace, clone your fork repo.
$ git clone https://github.com/YourUsername/SHCD2017.git
```

For more detailed information, refer to [Cloning a repository - User Documentation - GitHub Help](https://help.github.com/articles/cloning-a-repository/).

### 2.2 Work on your Branch

```bash
# Check out your branch representing for your group.
$ git checkout prj1lidar-Gx  # Replace the 'x' in the end with your group number.
```

Now you can get started to work around.

Commit your works in forthcoming periods by following:

```bash
$ git add <files modified or added>
$ git commit -m "message for current commit"

# Push the local commits to your remote fork repo
$ git push origin prj1lidar-Gx  # Replace the 'x' in the end with your group number.
```

For more detailed information, refer to [Adding a file to a repository using the command line - GitHub Help](https://help.github.com/articles/adding-a-file-to-a-repository-using-the-command-line/).

## 3. Pull Request

To submit your finished assignment, Open a pull request from your fork repo to the origin.

1. In the main page of your repo, navigate to your branch and click the `New pull request` button.
2. Select your branch for your group in both `base` and `compare` branch drop-down list.
3. Type in the necessary title and description and click `Create Pull Request` button.

For more detailed information, refer to [About pull requests - GitHub Help](https://help.github.com/articles/about-pull-requests/).
