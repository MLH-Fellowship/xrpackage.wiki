## XRPackage

https://github.com/webaverse/xrpackage/issues/64

> One idea for progressing on this would be to create a test page that can be accessed from the browser, running either Mocha or Jest, and then perhaps (would be very nice) running that page through Github Actions automation on each push.

> Testing would probably also be a good path to officially documenting the APIs, while also encouraging the documentation to keep in sync with the code + tests.

- Handling bad data (**medium**)
  - Assignee: @shu8
  - [ ] tests
  - [ ] docs
- Adding/removing packages from the scene (**easy**)
  - Assignee: @nicoledanuwidjaja
  - [ ] tests
  - [ ] docs
- Multiple XRPackageEngine on a page (**hard**)
  - [ ] tests
  - [ ] docs
- Import/export scene (**low priority**, **easy**)
  - [ ] tests
  - [ ] docs
- Race conditions testing (I expect there would be legitimate bugs discovered here) (**hard**)
  - [ ] tests
  - [ ] docs
- Rough performance measurement (parse/load/add/remove) (**hard**)
  - [ ] tests
  - [ ] docs
- Stress test for memory leaks (**hard**)
    @yahengsu
  - [ ] tests
  - [ ] docs
- Getting screenshots loaded (**easy**)
  - Assignee: @shu8
  - [x] tests
  - [x] docs
- "Wearing" packages as avatars (**easy**)
  - Assignee: @yahengsu
  - Clear test user data -> change avatarHash -> check if avatarHash is updated -> t.pass()
  - [x] tests
  - [x] docs
- Handling missing icons (**easy**)
  - Assignee: @nicoledanuwidjaja
  - [x] tests
  - [ ] docs
- Getting collision meshes (**medium**)
  - Assignee: @yahengsu
  - [x] tests
  - [x] docs
- Parsing all of the package types (**medium**)
  - Assignee: @shu8
  - [x] tests
  - [x] docs (**N/A**)
- Dynamically compiling XRPackages from files
  - Assignee: @shu8
  - [x] tests
  - [x] docs
- Dynamically generating XRPackages by adding files
  - Assignee: @shu8
  - [x] tests
  - [x] docs
- Download/upload packages programmatically (**medium**)
  - Assignee: @yahengsu
  - [x] tests
  - [x] docs

## CLI

https://github.com/webaverse/xrpackage-cli/issues/22

> The easy path here is probably to automate tests with Github Actions.

> There are some nontrivial interactions with logins, file mutations (baking), and remote servers that we should probably be verifying.
> 
> Yargs has some recommended structure: https://github.com/yargs/yargs/blob/master/docs/advanced.md#testing-a-command-module

- [ ] bake
- [ ] build
- [ ] cat
- [ ] count
- [ ] extract
- [ ] headers
- [ ] icon
- [ ] init
- [ ] inspect
- [ ] install
- [ ] login
- [ ] ls
- [ ] mint
- [ ] model
- [ ] privatekey
- [ ] publish
- [ ] run
- [ ] screenshot
- [ ] unpublish
- [ ] upload
- [ ] view
- [ ] volume
- [ ] wallet
- [ ] whoami