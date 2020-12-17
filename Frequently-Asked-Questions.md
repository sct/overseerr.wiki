**If you can't find a solution here, please ask on [Discord](https://discord.gg/PkCWJSeCk7).Please do not post questions on the GitHub issues tracker.**

## General

* [Why can't I see all my Plex users?](#general-q1)
* [Why does a request still say unavailable?](#general-q2)
* [I requested a movie and radarr did not search for it!](#general-q3)
* [I receive 409 or 400 errors when requesting a movie or tv show!](#general-q4)
* [How do I keep Overseerr up-to-date?](#general-q5)
* [Help! My request still shows unavailable even though it shows up in plex!?!](#general-q6)
* [Is is possible to set user roles in Overseerr?](#general-q7)

### General

#### <a id="general-q1">Q:</a> Why can't I see all my Plex users?
**A:** Users only appear _after_ they have authenticated with their Plex credentials for the first time. Local users cannot be created at this time. 

#### <a id="general-q2">Q:</a> Why does a request still say unavailable?
**A:** Availability is based off whether of not it is in Plex only.

#### <a id="general-q3">Q:</a> I requested a movie and radarr did not search for it!
**A:** Check your minimum availability in radarr. When an item is added but not available yet no search will be preformed. 

#### <a id="general-q4">Q:</a> I receive 409 or 400 errors when requesting a movie or tv show!
**A:** Verify your are running radarr and sonarr v3. Overseerr was developed for v3 and is not backward compatible.  

#### <a id="general-q5">Q:</a> How do I keep Overseerr up-to-date?
**A:** it is recommended that you you use a 3rd party updating mechanism for docker such as [Ouroboros](https://github.com/pyouroboros/ouroboros) or [Watchtower](https://github.com/containrrr/watchtower)

#### <a id="general-q6">Q:</a> Help! My request still shows unavailable even though it's in Plex!?!
**A:** Overseerr only supports the new Plex Movie agent. Please verify that your library is using the new agent.

#### <a id="general-q7">Q:</a> Is is possible to set user roles in Overseerr?
**A:** Unfortunately, this is not possible today. It is planned!
