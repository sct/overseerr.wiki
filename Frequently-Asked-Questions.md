**If you can't find a solution here, please ask on [Discord](https://discord.gg/PkCWJSeCk7). Please do not post questions on the GitHub issues tracker.**

## General

* [I receive 409 or 400 errors when requesting a movie or tv show!](#general-q1)
* [How do I keep Overseerr up-to-date?](#general-q2)

## User Management
* [Why can't I see all my Plex users?](#usermanagement-q1)
* [Is is possible to set user roles in Overseerr?](#usermanagement-q2)

## Requests

* [Why does a request still say unavailable?](#requests-q1)
* [I approved a requested movie and radarr didn't search for it!](#requests-q2)
* [Help! My request still shows unavailable even though it shows up in plex!?!](#requests-q3)


### General

#### <a id="general-q1">Q:</a> I receive 409 or 400 errors when requesting a movie or tv show!
**A:** Verify your are running radarr and sonarr v3. Overseerr was developed for v3 and is not currently backward compatible.  

#### <a id="general-q2">Q:</a> How do I keep Overseerr up-to-date?
**A:** It is recommended that you you use a 3rd party updating mechanism for docker such as [Ouroboros](https://github.com/pyouroboros/ouroboros) or [Watchtower](https://github.com/containrrr/watchtower)

### User Management

#### <a id="usermangement-q1">Q:</a> Why can't I see all my Plex users?
**A:** Users only appear _after_ they have authenticated with their Plex credentials for the first time. Local users cannot be created at this time.

#### <a id="usermangement-q2">Q:</a> Is is possible to set user roles in Overseerr?
**A:** Unfortunately, this is not possible today. It is planned!

### Requests

#### <a id="requests-q1">Q:</a> Why does a request still say unavailable?
**A:** Availability is based off whether of not it is in Plex only.

#### <a id="requests-q2">Q:</a> I approved a requested movie and radarr didn't search for it!
**A:** Check your minimum availability in radarr. When an item is added but not available yet no search will be preformed. 

#### <a id="requests-q3">Q:</a> Help! My request still shows unavailable even though it's in Plex!?!
**A:** Overseerr supports the new Plex Movie or the Legacy Plex Movie agent. Please verify that your library is using the new or legacy agent.

