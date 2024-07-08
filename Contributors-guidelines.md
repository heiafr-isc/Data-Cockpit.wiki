# Contributions Guide

We welcome contributions to the Data-Cockpit project!

## How to Contribute

Contributions to Data-Cockpit (fixing bugs, adding features, improving documentation) are welcome. We accept contributions via GitHub Pull Requests.

## Before Contributing

Before sending a Pull Request, please consider the following:

- Is the contribution entirely your own work ? Updating the contributor list available at the top of each source file is appreciated, but not mandatory
- Is the code adequately commented so that people can understand how it is structured? 
- Are there documentation or examples that accompany the code contributions? Don't forget to link these documents. 
- Are comments and documentation written in clear English, with no spelling or grammar errors?


If the contribution contains multiple commits, are they grouped together into logical changes (one major change per pull request)? Are any commits with names like “fixed typo” squashed into previous commits?

If the contribution responds to one or multiple opened issues, please let us now in the Pull Request description.

If you’re unsure about any of these points, please open the Pull Request anyhow and then ask us for feedback.

## Pull Request Process

When opening a Pull Request, you'll have to complet the suggested template. Please, make sure to follow the instructions the template gives. 
It is important to NOT DELETE the comments in the template to allow proper behavior of the CI workflow that may be triggered once the Pull Request is accepted. 

After you open the Pull Request, there will probably be some discussion in the comments field of the request itself, make sure to check that out as maintainers could have some questions for you. 

Once the Pull Request is ready to merge, your changes will be added to the proper project branch.


## Contribution Guideline

### Checklist

- Check if your proposal has no similarities to the existing project pull-requests.
- Use the Data-Cockpit style guide (coming soon).
- Update the header to all modified source files if you want to inform of your contribution.
- Add inline comments if needed.
- Test the example.

### Header

Every source file includes the project header. You should not modify its content, unless if you wish to inform of your contribution in the contributor list section. 

If that's the case, you can add some description about the contribution, links to the documentation, or your contributor's name. Just keep it simple and short.

**Header Example:**

```java
/*
 * // Existing header content (DO NOT UPDATE)
 * ...
 *
 *
 * Contributor list -
 *
 * Johnny John Johnson (Github : JJJdude [optional mail]) - july 2024
 * Improved Javadoc for methods "showFram()" and "addMember()"
 *
 * // Previous contributors info
 */
```
Maintainers and reviewers can refuse a Pull Request or ask for modification/improvement. This applies to the header modification as well. 