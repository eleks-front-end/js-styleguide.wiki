Another useful thing, not directly related to linters and ESLint, is running all your tests before each commit. You might think that Continuous Integration services, like Jenkins, TeamCity, Travis or Bamboo, will do the job, yes, they will, but, after all, *less failing builds is better*.

If you're using **Git** as a version control system, good news. Git provides the ability to run custom scripts when some specific action occurs. This scripts are named ```hooks```. Hooks are stored in ```.git/hooks``` directory.

One of useful hooks, we'll take a look at today, is ```pre-commit``` hook.

Git ```pre-commit``` hook, is a script that will run every time before any commit. So why not to run our tests before every commit.

```bash
#!/bin/sh
red="\033[0;31m"
yellow="\033[1;33m"
green="\033[1;32m"
reset="\033[0m"

read -a changed_files <<< $(git diff --cached --name-only --raw)

# check if there're any JS related files in commit
runTests=false
for file in "${changed_files[@]}"
do
    extension="${file##*.}"
    case $extension in js | coffee | jsx | ts | es6) runTests=true; break;;
    esac
done

[[ $runTests == false ]] && exit 0;


# now if your "package.json" isn't in the root directory
# just "cd" there
# eg.
# cd folder/with/my-package
printf "${yellow}Starting Unit Tests for JS Files:${reset}\n"
# now lets run tests
# eg.
# karma start --single-run --browsers PhantomJS --reporters dots
# or
# eslint .
# or
# mocha --colors --bail
# but we'll do more general
npm test


# now if tests failed let's abort commit by "exit 1"
# if not, congratulations, commit is now in Git
testResults=$?
if [ $testResults -eq 1 ]
then
    echo -e "${red}\n Tests FAILED\n\n commit ABORTED${reset}"
    exit 1
else
    echo -e "${green}\nOK\n${reset}"
fi
exit 0
```

To use this script create ```pre-commit``` file is ```.git/hooks``` directory and paste the code there.

> Note! This might now be the most recent version of the script, to get the latest
version, take a look at this [gist](https://gist.github.com/husa/87a8d8f8ae24664a1344)
