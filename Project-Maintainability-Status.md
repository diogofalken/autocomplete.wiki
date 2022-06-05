## Description

Fig has over 18,000 stars, an active community, and everything works so quickly. We regarded it a simple project with a well-balanced cost-to-effort ratio because all the documentation, source code, and issues have a template, and the key contributors ensure that they ask clarifying questions before labelling a new issue and people start working on it.

It is often tough for initial contributors to jump in and start contributing, but in this instance, the documentation is clear and concise, the source code is legible, and the structure is straightforward, which made it easier for us to determine where and how to add our new features.

We consider the project still in the *evolution* phase, with new issues emerging and people working diligently to implement/resolve them as soon as possible. With the support of the core contributors, we had a pleasant experience and everything went as planned.

## Quality level of knowledge artefacts

### Documentation

**Rating**: 5

**Description**: The fact that Fig documentation are so straightforward and to the point enhances the whole experience and makes it simple to contribute.

### Source Code

**Rating**: 5

**Description**: The source code is understandable, with a straightforward structure and clear instructions for adding new features or fixing bugs. They took great care to review the PRs carefully to ensure that it follows the same structure.

### Community Support

**Rating**: 4

**Description**: In our experience the Pull Request flow was great and even tough we caught the easter holidays the responses were quick and the feedback was accurate. On the other hand, on the issue management side, we wished to obtain a previously created issue for which one of us has yet to be assigned even the PR is already accepted and merged. In contrast, in the issue we created, everything proceeded as intended.

![image](https://user-images.githubusercontent.com/39312512/172063462-c4444b71-d333-4e63-980b-a51dfd205927.png)
![image](https://user-images.githubusercontent.com/39312512/172063475-ba4d4890-2f04-4e57-b459-946a98ed2a0c.png)


### Github and Automations

**Rating**: 5

**Description**: They follow 95% of the community standard proposed by Github, which means they have things like:

* Descriptions
* Clear and well written README
* Code of conduct
* Contributing
* License
* Issue and Pull request templates

In addition, they have `husky` scripts to lint and format before committing, which ensures that all of the code has the same structure even before committing.

They have their own Github workflows that aid in automating the team's processes:

* `build.yml`: responsible for building and release new specs
* `danger.yml`: checks all the pull requests
* `lint.yml`: runs linter
* `typecheck.yml`: typechecks the files 