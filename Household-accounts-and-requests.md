# Household accounts and requests

The first account created on a fresh install is the **admin**. There's no
public signup — the admin adds everyone else in **Settings → Account**.

## Members

Members get the whole app — Discover, Search, favorites, calendar, the library
— but instead of adding titles to Sonarr/Radarr directly they press
**Request**. Their own Requests tab shows what's pending, declined, or already
downloading.

## The admin's queue

**Requests** lists everything waiting. Approve or decline one at a time, or
**Approve all** to clear the queue. The requester is notified either way, and
Settings → Activity keeps a record of who asked for what and who reviewed it.

**Manually approve** covers the case Sonarr can't resolve on its own — a show
with no TVDB id on its TMDb record. You get a link straight to Sonarr's search,
add it by hand, and mark the request approved so the requester isn't left
wondering.

Only admins can connect or reconfigure integrations, and only admins can add
or remove accounts.
