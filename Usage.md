![settings tree structure](http://digitalborderlands.com/cityhall/assets/img/screenshot.1.png)
Settings are stored in a tree structure, and allow for user-specific overrides. Each user is given his specific override at runtime, and if that doesn't exist, the default.

Settings are then duplicated across environments, which means that the development defaults and overrides can be different from the QA defaults and overrides, although they share the same path.


***

![basic settings management](http://digitalborderlands.com/cityhall/assets/img/screenshot.2.png)
Settings are stored in a tree structure, and allow for user-specific overrides. Each user is given his specific override at runtime, and if that doesn't exist, the default.

Settings are then duplicated across environments, which means that the development defaults and overrides can be different from the QA defaults and overrides, although they share the same path.

***

![user settings and permissions](http://digitalborderlands.com/cityhall/assets/img/screenshot.3.png)
The heart of the system is a lightweight set of users/permissions and environments. Anyone can create a user or an environment, and user permissions are set on a per-environment basis.