Server documentation: [https://docs.tak.gov/api/takserver#tag/mission-api](https://docs.tak.gov/api/takserver#tag/mission-api)

# API wrappers

## `getMission()`

**Usage:** `getMission(name)`

Returns the full mission with name `name`

## `getMissionRole()`

**Usage:** `getMissionRole(name)`

Returns the role of the certificate user in the mission `name`

## `getMissionSubscriptions()`

**Usage:** `getMissionSubscriptions(name)`

Returns all subscriptions for mission `name`

## `getMissionSubscriptionRoles()`

**Usage:** `getMissionSubscriptionRoles(name)`

Returns all roles for users subscribed to mission `name`

## `createMission()`

**Usage:** `createMission(name, creatorUid, group="", defaultrole="", classification="")`

Creates a mission. You will want to save the token in the returned data for further use.

## `createMissionSubscription()`

**Usage:** `createMissionSubscription(name, uid, topic="", password="", secago="", start="", end="")`

Creates a mission subscription. You will want to save the token in the returned data for further use.

## `setMissionRole()`

**Usage:** `setMissionRole(name, clientUid, userName, role, token)`

Sets the role for a user in mission `name`. Possible roles are: `"MISSION_OWNER"`, `"MISSION_SUBSCRIBER"`, `"MISSION_READONLY_SUBSCRIBER"`

## `addMissionContent()`

**Usage:** `addMissionContent(name, uids, creatorUid, token)`

Adds uids to a mission. uids is a list (`[]`) of UIDs of CoTs sent to the server before the addMissionContent call. Those CoTs must be sent
to a stream input which has archiving enabled and they must contain the attribute `<marti><dest mission="missionname"></marti>` in the detail attribute.

> [!NOTE]
> Hashes will be implemented later. It's on my list.<br>

## `removeMissionContent()`

**Usage:** `removeMissionContent(name, uid, creatorUid, token)`

Removes object `uid` from mission `name`
