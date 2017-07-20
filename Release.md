As `idgray` is scoped to the `bordertech` organisation in `npm`, only members of the bordertech organization can release new versions.

By default, any `scoped` package is published as `private`. However, as bordertech does not have private packages, npm publish will fail unless you pass the `access` flag.

    npm publish --access public

[Publishing an Org Scoped Package](https://www.npmjs.com/docs/orgs/publishing-an-org-scoped-package.html)

[Configuring npm for your org](https://www.npmjs.com/docs/orgs/configuring-npm-for-your-org.html)

[Learn more about the `publish` command](https://docs.npmjs.com/cli/publish)

