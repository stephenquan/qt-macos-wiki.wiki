Notarization starts working if the **Install AppName** IFW app bundle included in the dmg is signed with `--options runtime --timestamp` option

```sh
codesign --force --verify --verbose --sign "Developer ID Application: ESRI (75Z67E6SV2)" --options runtime --timestamp "$DMGCONTENTDIR/Install ${PRODUCTNAME}.app"
```

Above command line option ensures that below new notarization requirements are met

- Enable the Hardened Runtime capability for your app and command line targets, as described in Enable hardened runtime.
- Include a secure timestamp with your code-signing signature. (The Xcode distribution workflow includes a secure timestamp by default. For custom workflows, include the --timestamp option when running the codesign tool.) 

Although the actual app binary and Qt Framework libraries bundled with the DMG don't satisfy above requirements, notarization succeeds with the changes made only to the "Install AppName" IFW app bundle  

References:
 - [//devtopia/Melbourne/appstudio-desktop/issues/1147](//devtopia/Melbourne/appstudio-desktop/issues/1147)