This is a pre commit hook to automatically run linters before a commit can be made.

# Instructions

1. If you have never added any pre commit hooks to this project:
   * Add the code for the hook to `[project]/.git/hooks/pre-commit.sample`
   * Rename [`project]/.git/hooks/pre-commit.sample` to `[project]/.git/hooks/pre-commit` (remove the .sample)
2. If you have added pre commit hooks to this project:
   * Add the code for the hook to your already existing `pre-commit` file in `.git/hooks`

**NOTE:** It is usually a better idea to actually rename the sample file rather than create a new file and name it `pre-commit` because the permissions have to change. If you do decide to create a new file you need to update the permissions of it with `chmod +x pre-commit`. 

You should now have a pre-commit file inside of `.git/hooks` that contains the given hook.

```sh
#!/bin/sh
#
# To use, store as .git/hooks/pre-commit inside your repository and make sure it has "execute" permissions.
#
# This script does not handle file names that contain spaces.
#
# It runs all the checks. If any of the checks fail, it doesn't stop, but rather collects all the errors.
#

has_errors=0

# get go files to check against
gofiles=$(git diff --cached --name-only --diff-filter=ACM | grep '.go$')
[ -z "$gofiles" ] && exit 0

# go fmt
unformatted=$(gofmt -l $gofiles)
if [ -n "$unformatted" ]; then
    echo >&2 "Go fmt check results:\nFiles must be formatted with gofmt. Please, run:"
    for f in $unformatted; do
        echo >&2 " gofmt -w $PWD/$f"
    done
    echo "\n"
    has_errors=1
fi

# go line
make lint
status=$?

echo "got status $status"

if [ $status -ne 0 ]; then
    has_errors=1
fi
# lint_errors=false
# for file in $gofiles ; do
#     lint_result="$(make lint $file)" # run golint
    
# done
# if [ $lint_errors = true ] ; then
#     echo "\n"
# fi

exit $has_errors
```