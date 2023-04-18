# USWDS Theme Demo Updates
Updating the uswdsThemeDemo in `examples` runs the risk of inadvertenly overwriting content in the demo community. In short, when deploying a community programatically, all pages and routes get overwritten. For that reason, it is important to retreive content from the community before pushing back to the org.

1. Commit your working state
2. Retrieve latest changes present in Experience Builder

- `sfdx force:mdapi:retrieve -r examples/uswdsThemeDemo -k examples/uswdsThemeDemo/package.xml --unzip -u {username}`

3. Copy files from `unpackaged` folder into `examples/uswdsThemeDemo`. Compare diff and commit retrieved changes.
4. {{make any code updates}}
5. Deploy changes back to org

- `sfdx force:mdapi:deploy -d examples/uswdsThemeDemo -w 100 -u {username}`
