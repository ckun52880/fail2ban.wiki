### <img src="https://avatars1.githubusercontent.com/u/1087378?v=3&s=200" height="64" align="middle"/> Fail2ban · Welcome to the fail2ban wiki!

### Getting started
* [How fail2ban works](How-fail2ban-works)
* [Developers documentation](https://fail2ban.readthedocs.io)
* [Best practice](Best-practice)

---
### HowTo's
* [Install fail2ban on your Linux distribution](How-to-install-fail2ban-packages)
* [Install or upgrade fail2ban manually](How-to-install-or-upgrade-fail2ban-manually)
* [Test newer fail2ban version](How-to-test-newer-fail2ban-version-resp.-use-fail2ban-standalone-instance)
* [Create standalone instance](How-to-test-newer-fail2ban-version-resp.-use-fail2ban-standalone-instance)
* [Ban something other as host/IP, like user or e-mail](How-to-ban-something-other-as-host-(IP-address),-like-user-or-mail,-etc.)
* [Fail2Ban and Docker](https://github.com/fail2ban/fail2ban/wiki/Fail2Ban-and-Docker)

---
### FAQ
* #### Banning
  - [Fail2ban does not detect some authentication failures or ban doesn't occur](How-fail2ban-works)
  - [Ban takes place but does not work, the intruder is still able to connect and continues an attack](How-fail2ban-works)
  - [Fail2ban detects resp. incorrectly blocks some authentication attempts as failure (e. g. bans my IP address)](How-fail2ban-works)
  - [Fail2ban does not ban and logs include iptables v...: unknown option "-w"](How-fail2ban-works)
  - [After Fail2ban starts, I'm not seeing the filter chains I expect as per my configuration](How-fail2ban-works)

* #### Configuration
  - [Proper fail2ban configuration](Proper-fail2ban-configuration)
  - [Fail2ban Troubleshooting](Troubleshooting)
  - [How fail2ban substitution resp. runtime interpolation works](How-fail2ban-substitution-resp.-runtime-interpolation-works)
---
#### Design
* #### Directory, Files, and File Formats
  - [Directory Layout]
  - [File Names and Format]
---
### Miscellaneous
* #### Fail2ban in PHP (powered by [Viktor Szépe](/szepeviktor)):
  - [Ban IP addresses on shared hosting where Fail2ban is not available](Ban-IP-addresses-on-shared-hosting-where-Fail2ban-is-not-available)
* #### Fail2ban on OpenWRT:
  - https://github.com/peci1/fail2ban_openwrt
* #### Troubleshooting Regex
  - [Developing and Troubleshooting Regex in Fail2ban](Developing-Regex-in-Fail2ban)
* #### Sharing Fail2ban IP lists over the Internet with vallumd
  - https://codeberg.org/stintel/vallumd