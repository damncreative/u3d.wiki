# ``` u3d ``` Documentation

## Why u3d?

Manage own unity3d asset packages. Load assets by versions.
Manage custom asset changes per project and more.

Is not a replacement for the Asset Store but could be!

## Upcoming changes in Version 0.4.x - 1.x

### ``` u3d ``` commandlist (unity3d):

| CLI | Command   | Description                                |
|:----|:----------|:-------------------------------------------|
| u3d | new       | create a new unity3d project               |
| u3d | init      | create an u3d.json                         |
| u3d | install   | add u3d assets from registry or git link   |
| u3d | uninstall | remove u3d assets                          |
| u3d | update    | update u3d assets                          |
| u3d | open      | open project with current selected unity3d |
| u3d | test      | run tests                                  |
| u3d | build     | build project                              |
| u3d | run       | run defined command from scripts           |
| u3d | list      | list dependencies of project               |
| u3d | login     | auth to registry                           |
| u3d | logout    | remote auth                                |
| u3d | version   | show or set version of project             |
| u3d | publish   | publish project to registry                |
| u3d | unpublish | remove asset from registry                 |
| u3d | deprecate | deprecate versions in registry             |
| u3d | search    | search assets in registry                  |
| u3d | ignore    | creates an unity3d ignore file             |

### ``` u3dvm ``` commandlist (unity3d version manager):

| CLI   | Command   | Description                               |
|:------|:----------|:------------------------------------------|
| u3dvm | list      | show current installed version of unity3d |
| u3dvm | install   | install unity3d version                   |
| u3dvm | uninstall | uninstall unity3d version                 |
| u3dvm | use       | use selected unity3d version              |
| u3dvm | default   | set selected unity3d version as default   |
| u3dvm | proxy     | set proxy to use for download             |
| u3dvm | root      | directory where to store unity3d versions |
| u3dvm | version   | show version of current unity3d version   |

### ``` u3dar ``` commandlist (unity3d asset registry):

| CLI   | Command | Description                   |
|:------|:--------|:------------------------------|
| u3dar | start   | start a local registry server |
| u3dar | list    | list started registry server  |
| u3dar | stop    | stop a local registry server  |

### Public and Private Registry

* Public Assets (Free for all)
* Private Assets (Only available with allowed access)
    * Personal
    * Organizations
* Commercial Assets (Only availavle after bought)

### Updated / New Config Files

* ``` u3d.json ```
* ``` .u3drc ```

### Simple convention and more less configurations

* preferred project structures
* reusable assets seperated from main project
* Simple setup also for big teams

## < 0.3.x

everything deprecated!
