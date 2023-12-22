# Review process

## AUTO-RT check:
"Once a developer/contributor opens a pull request, it will automatically trigger the `cobalt_CI` workflow to conduct regression testing:

![image](https://github.com/NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC/assets/143743249/502ad1b0-8014-4560-bdb3-dd31408b4865)
 

This testing includes three main checks:

 - compile/build mom6sis2-cobalt
 - run 1D column test
 - Check against baseline answers

You can click on `Details` to see the progress of the workflow.If everything goes well, you should see a green check mark, as shown in the screenshot above. If not, please identify the step at which the crash occurred. If it is due to the baseline check, please highlight the reason why your PR will cause a change in results and provide a new baseline under `ocean_BGC/.github/ref/OM4.single_column.COBALT.p4/docker-linux-gnu`. The code manager won't assign any reviewers if the PR does not pass AUTO RT check.

## Reviewer approval
Once the PR passes the AUTO RT check, the code manager will assign appropriate reviewers to review the PR. It requires at least one approval before merging the PR back into the main branch.