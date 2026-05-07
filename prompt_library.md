# Prompt Library
This prompt library is intended to be used by developers looking to increase their efficiency with AI tooling (Codex, Claude Code, etc.).
It is geared toward code-centric roles with well-defined deliverables.
Please take and modify these prompts to fit your exact role and use case.

NOTE: These original prompts are intentionally vague in the hopes that they will provide inspiration.  
Feel free to submit a PR with suggested additional prompts that you have found valuable.

## Using Plan Mode:
This is equally helpful when building in large, pre-existing code bases or when starting a project from scratch. Plan mode allows the agent to gain the necessary context for the project/changes, confer with you for clarity on details it deems important. Crucially, it allows you to review the plan, identify shortcomings, and propose alternate strategies/tools/approaches. 

Plan mode should be used when you want to have a large task the agent needs to complete and you want to ensure it has all the details it needs to complete the task on its own.  You can pair this with the looping prompts to further autonomize the agent.  

- Create a plan to resolve this merge conflict.  Ask me questions to steer the plan when you need clarity. 
- Create a plan to update our `<your product here>` API module to the latest release.  Be sure to identify dependencies and locate other areas in the code base that rely on this existing module. 
- I need to write unit tests for the various API endpoints.  Please create a plan to isolate and test each endpoint then build out a workflow that tests them in conjunction with each other. Common workflows our users will perform include: `<list your expected workflows here>`
- I need to migrate my network to a new IP subnet. Create a plan to shift the devices from subnet `your current subnet` to `your new subnet`.  Example steps to include: Identify the devices in the network that need to be reconfigured | Log into the devices | Configure the new subnet | Validate the new subnet is functional and all devices can be reached (this includes checking endpoints as well as the networking devices) | Remove the old subnet from the devices (do not save the config yet) | Validate the network is still operational | Save the new config

## Looping Prompts 
I find these very helpful when debugging a long-running script with multiple tests/functions and do not have the time to babysit both the script execution and the agent.

- Examine the results from the archive (`path/to/archive`) and identify the errors and common failure patterns.  Attempt to fix the errors then re-run the script to validate the fix.  Repeat this process up to 20 times or until the script `<insert your passing criteria here>` successfully. 

## Basic error correcting prompts
These are quick, one-shot prompts to instruct the agent to review a log message and prescribe/apply a fix.

- Examine the results of the script run and identify a fix.
- I am seeing this error in the logs: `paste the error message here` Please examine the relevant files/lines and correct the error. 
