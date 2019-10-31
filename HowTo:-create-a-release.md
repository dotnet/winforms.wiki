1. Merge the current master int a release branch
    ```powershell
    git fetch --all
    
    # checkout branches
    git checkout -B "release/3.0" "origin/release/3.0"
    git checkout -B master "origin/master"
    
    # merge
    git merge --no-ff --strategy=ours "release/3.0"
    ```

1. ❗️  Carefully review the changes

1. Push the changes.
    ```powershell
    # switch branches and push
    git branch -D "release/3.0"
    git checkout -b "release/3.0"
    git push -u --force --recurse-submodules=check --progress "origin" "release/3.0"
    ```

1. Update the branding in [eng/Versions.props](https://github.com/dotnet/winforms/blob/master/eng/Versions.props#L6)

1. Create a release tag and push it
	1. Browse to [Core SDK latest](https://maestro-prod.westus2.cloudapp.azure.com/19/https:%2F%2Fgithub.com%2Fdotnet%2Fcore-sdk/latest/graph) or [Core setup latest](https://maestro-prod.westus2.cloudapp.azure.com/19/https:%2F%2Fgithub.com%2Fdotnet%2Fcore-setup/latest/graph) and look at the build number and commit of winforms that’s in core-sdk
	1. Checkout the release/3.0 branch for winforms
	1. Create a new tag like this: git tag -a 4.8.0-preview6.190603.7 -m "preview 6 tag"
		1. 4.8.0 because it matches all our previous release tags
		1. Change the preview number to the current release
		1. 190603.7 because that matches the build number on the site above (if the Date Produced column for the "winforms" row is old, you'll need to wait for the core-setup build to finish)
	1. Push the tag to the origin like this: `git push origin 4.8.0-preview6.190603.7`




# Tagging release
1. browse to https://maestro-prod.westus2.cloudapp.azure.com/
2. select the correct channel
3. select dotnet/core-setup
4. The `winforms` line shows what commit made it into core-setup, that's the commit that needs to be tagged. Use the build number from that page to figure out what goes in the tag

