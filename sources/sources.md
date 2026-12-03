# Sources

General list of documentation, code and environments used for QA of the mysdworx app.

## API documentation
- Functionalities API (FAPI), technical documentation: https://api.sdworx.com/functionalities-doc-functional/
- Messaging API (MAPI), ACC: https://app.acc.sdworx.com/messaging/documentation/index.html
- App BFF gateway, ACC base URL: https://api.acc.sdworx.com/mysdworxappgateway

## Code repositories (Azure DevOps, org `sdworx`)
- Channels.ApiGateway (app BFF), project Digital Channels: https://sdworx.visualstudio.com/Digital%20Channels/_git/Channels.ApiGateway
- FunctionalitiesEvents (activity events → MAPI messages and templates), project **Channels Content**: https://sdworx.visualstudio.com/Channels%20Content/_git/FunctionalitiesEvents
- Channels.FeatureManagement (Feature Management + User Settings API, `src/Channels.UserSettings.Web`), project Digital Channels: https://sdworx.visualstudio.com/Digital%20Channels/_git/Channels.FeatureManagement
- my-sdworx (portal; technical docs in `/docs/Technical-documentation`), project Digital Channels: https://sdworx.visualstudio.com/Digital%20Channels/_git/my-sdworx

## Adjacent local repos
- BFF endpoint overview: `C:\Code files\APP automation\shared\schemas\openapi\bff.md`
- Appium/WebdriverIO project: `C:\Code files\Automation on device`

## Azure DevOps
- Board and work items, project Digital Channels: https://sdworx.visualstudio.com/Digital%20Channels
- Functional documentation (wiki): `Digital-Channels.wiki` → `/Channels App/mysdworx app/Functional documentation`
- QA Hub (wiki): `Digital-Channels.wiki` → `/Channels App/Test Documentation/QA Hub`
- Master test plan: Release testing: mysdworx app master (ID `1132029`)

## Local reference material (this repo)
- Claims API and functional context: [resources/claims](../resources/claims)
- Document parser (receipt autofill): [resources/document-parser](../resources/document-parser)
- Forms: [resources/forms](../resources/forms)
- Payslips: [resources/payslips](../resources/payslips)
- Inbox / to-do: [resources/inbox](../resources/inbox)
- Firebase Analytics tracking: [tools/tracking/README.md](../tools/tracking/README.md)
