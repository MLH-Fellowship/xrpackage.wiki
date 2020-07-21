## XRPackage

https://github.com/webaverse/xrpackage/issues/64

> One idea for progressing on this would be to create a test page that can be accessed from the browser, running either Mocha or Jest, and then perhaps (would be very nice) running that page through Github Actions automation on each push.

> Testing would probably also be a good path to officially documenting the APIs, while also encouraging the documentation to keep in sync with the code + tests.

- Parsing all of the package types
  - [ ] tests
  - [ ] docs
- Handling bad data
  - [ ] tests
  - [ ] docs
- Handling missing icons
  - [ ] tests
  - [ ] docs
- Adding/removing packages from the scene
  - [ ] tests
  - [ ] docs
- Getting screenshots loaded
  - [ ] tests
  - [ ] docs
- Getting collision meshes
  - [ ] tests
  - [ ] docs
- "Wearing" packages as avatars
  - [ ] tests
  - [ ] docs
- Download/upload packages programmatically
  - [ ] tests
  - [ ] docs
- Multiple XRPackageEngine on a page
  - [ ] tests
  - [ ] docs
- Import/export scene
  - [ ] tests
  - [ ] docs
- Race conditionstesting (I expect there would be legitimate bugs discovered here)
  - [ ] tests
  - [ ] docs
- Rough performance measurement (parse/load/add/remove)
  - [ ] tests
  - [ ] docs
- Stress test for memory leaks
  - [ ] tests
  - [ ] docs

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