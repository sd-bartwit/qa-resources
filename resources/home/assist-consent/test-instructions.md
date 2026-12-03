# API | UserSettingsAPI | Support new setting AssistCharacteristicConsent: test instructions

[User Story 1418634](https://sdworx.visualstudio.com/Digital%20Channels/_workitems/edit/1418634) · state **Resolved** (board: In validation, tags ACC, DEV) · assessed 2026-12-03

## What it is
The **User Settings API** (`Channels.UserSettings.Web`, in the `Channels.FeatureManagement` repo) stores small per-profile settings: a name, a text value and optional tags. The portal uses it for the salary notification toggles. A setting name is only accepted if it is in the API's fixed list of known settings (the `Setting` enum).

The parent feature is [1374269 AI Assist | Improve way of working with accessRights](https://sdworx.visualstudio.com/Digital%20Channels/_workitems/edit/1374269), so the new setting most likely stores whether a user gave consent for AI Assist. Assist is the "Tap to ask Assist" tool on the home screen (see [../aitool](../aitool)).

## What changed
| Change | Source | What it does | Risk |
|--|--|--|--|
| New setting name `AssistCharacteristicConsent` | [PR 214660](https://sdworx.visualstudio.com/Digital%20Channels/_git/Channels.FeatureManagement/pullrequest/214660), merge commit `96738856` | Adds the name to the list of known settings, so the API now accepts it for read, write, delete and tags. One line, one file (`Models/Setting.cs`). | Low for the API itself. |
| No value validation | (not in PR) | Any text value is accepted, including empty or non-boolean values. Only `TimeZoneInfoId` has value checks. | Consumers may store unexpected values. |
| No default | (not in PR) | No default value exists in code. A default only exists if someone stores one for the empty profile ID. | Reading for a user who never set it returns an empty list. |
| No consumer yet | (not in PR) | No other code in Digital Channels uses the name yet, including the app BFF and the portal. | Nothing to test end to end yet. |

The ticket's only context is a screenshot of a chat message: *"changes in the UserSettingsService are required when adding a new setting type. Service is owned by the app team."* The `UserSettingsService` inside this API is generic and needed no change. The message most likely refers to a consumer-side service (app BFF or the Assist side). That work is not part of this PR. **Assumption, confirm with the developer.**

## The key element to test
The User Settings API accepts `AssistCharacteristicConsent` for every operation, and nothing else changed.

Use the v2 endpoints of the User Settings API (base URL: ask the developer). Reading needs a token with the `usersettings` scope; writing also needs the manage scope.

1. **Create:** `POST /api/2.0/usersettings` with body `{"name":"AssistCharacteristicConsent","value":"true"}` → **204**.
2. **Read one:** `GET /api/2.0/usersettings/AssistCharacteristicConsent` → **200**, value `true`, `isDefault: false`.
3. **Read all:** `GET /api/2.0/usersettings` → the list contains the new setting.
4. **Update:** POST again with `"value":"false"`, then GET → value `false`.
5. **Tags:**
   - `PUT /api/2.0/usersettings/AssistCharacteristicConsent/tag/qa` → **204**, and GET shows tag `qa`.
   - `DELETE /api/2.0/usersettings/AssistCharacteristicConsent/tag/qa` → **204**, and the tag is gone.
   - A tag containing `|` → **400**.
6. **Delete:** `DELETE /api/2.0/usersettings/AssistCharacteristicConsent` → **204**. Afterwards GET returns an empty list (or the default, if one is stored).
7. **Unknown name:** a misspelled name such as `AssistCharacteristicConsentX` → **400**. This proves the list still blocks unknown names.
8. **Permissions:** writing with a token that has only the `usersettings` scope → **403**.
9. **Linked profiles:**
   - Writing with `?profile_id=<your own linked profile>` → **204**.
   - A profile that is not yours → **400** ("Profiles do not belong to current user").
10. **Regression (portal):** Settings → Account → Preferences: the salary push and email toggles still load and save. The portal matches settings by name, so a stored consent value does not affect it (verified in code).

## Can't test / open questions
- **Access:** what is the ACC base URL or Swagger page of the User Settings API? How does QA get a token with the `usersettings` and manage scopes?
- **Deployment:** is merge commit `96738856` deployed to ACC?
- **Values:** what are the valid values (`true`/`false`, a date, a version)? Should the API reject anything else? Currently it does not.
- **Default:** should there be a default value, and who stores it?
- **Consumer:** which "UserSettingsService" does the screenshot refer to, and is there a ticket for the consumer side? End-to-end testing in the app or Assist depends on that work.

## Sources used
- Work item: [1418634](https://sdworx.visualstudio.com/Digital%20Channels/_workitems/edit/1418634), parent [1374269](https://sdworx.visualstudio.com/Digital%20Channels/_workitems/edit/1374269)
- PR: [214660 new setting AssistCharacteristicConsent](https://sdworx.visualstudio.com/Digital%20Channels/_git/Channels.FeatureManagement/pullrequest/214660)
- Code (Channels.FeatureManagement, `src/Channels.UserSettings.Web/`):
  - `Models/Setting.cs`: the list of known settings (changed)
  - `Services/UserSettingsService.cs`: storage logic, generic
  - `Services/UserSettingsValidator.cs`: value and tag validation
  - `Controllers/UserSettingsV2Controller.cs` and `UserSettingsManagementV2Controller.cs`: read and write endpoints
  - `Infrastructure/AuthSetup.cs`: token scopes
- Portal consumer: `my-sdworx.web/Features/Users/UserPreferencesService.cs` (my-sdworx repo)
