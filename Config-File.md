# Configuration File (feature not implemented yes)

The configuration file is a primary for large projects to share packages of
assets, scripts and more.

The main reason behind this idea is, to easily update dependencies between
projects without reimporting anything inside the Unity3D editor.


Default Setup is:

```
Root folder on computer (example name: MyGameProject):

- Main Project
- - Assets
- - - MyGameProjectAssets
- - - MyGameProjectSources
- - ProjectSettings
- - u3d.json (optional)

- Assets Project
- - Assets
- - - MyGameProjectAssets
- - ProjectSettings
- - u3d.json (optional)

- Source Project
- - Assets
- - - MyGameProjectSource
- - ProjectSettings
- - u3d.json (optional)

- u3d.json
```

Each project can be a git repository. The main reason behind this solution
is to split a large project. [Read more in "Large Projects" section](/Large-Projects).

Default Config File for Default Setup:

```JavaScript
{
  "name": "MyGameProject",
  "projects": {
    "main": {
      "path": "Main Project",
      "dependencies": [ // Array of Relative Pathes
        "Assets Project/Assets/MyGameProjectAssets", // Default loading the Assets
        "Source Project/Assets/MyGameProjectSources" // Default loading the Sources
      ]
    },
    "assets": {
      "path": "Assets Project",
      "dependencies": [ // Array of Relative Pathes
        "Source Project/Assets/MyGameProjectSources" // Default loading the Sources
      ]
    },
    "sources": {
      "path": "Source Project",
      dependencies: [ // Array of Relative Pathes
        "Assets Project/Assets/MyGameProjectAssets" // Default loading the Assets
      ]
    }
  }
}
```

You can simply extend the dependencies like this:

```JavaScript
{
  ...,
  "projects": {
    ...,
    "assets": {
      ...,
      "dependencies": [
        ...,
        "Other Project/Assets/SomeImportantAssets", // Optional Addition Require all Assets in Folder
        "Other Project/Assets/OtherImportantAssets/Example.unity", // Requiring a scene - will also require all deps of the scene
        "Other Project/Exports/MyDummy.unitypackage", // Require a unitypackage
      ]
    }
  }
}
```

You can also do this **(possible but not recommended!)**:

```JavaScript
{
  ...,
  "projects": {
    ...,
    "assets": {
      ...,
      // standard assets - String Array
      "standardDependencies": [
        "Character",
        "Environment",
        "CustomStdAsset" // Self defined standard asset
      ],

      // Assets in u3d asset manager registry - Object
      "u3dDependencies": {
        "awesome-caribbean-tree-textures": "3.0.0" // version of asset
      }
    }
  }
}
```

If a project folder contains an u3d.json file, this file will be loaded
**before**.

A u3d.json for only one project (inside project folder) could look like this:

```JavaScript
{
  // required
  "name": "Asset Project",

  // optional
  "description": "My asset project"
  "version": "0.1.0",
  "author": "John Doe <john@doe.com>",
  "private": true
  "repository": {
    "type": "git",
    "url": "https://github.com/johndoe/asset-project.git"
  },
  "keywords": [
    "asset",
    "project"
  ],
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/johndoe/asset-project/issues"
  },
  "homepage": "https://github.com/johndoe/asset-project",

  // If AssetServer is given - u3dam update will update this too
  "assetServer": {
    "ip": "127.0.0.1", // This is default and don't have to be given
    "port": "10733", // This is default and don't have to be given
    "username": "",
    "password": "",
  }

  // Default Dependencies - String Array
  "dependencies": [
    "/absolute/path/to/an/assetfolder",
    "/absolute/path/to/an/assetfile.unity",
    "/absolute/path/to/an/assetfile.unitypackage",

    "./relative/path/to/an/assetfolder",
    "./relative/path/to/an/assetfile.unity",
    "./relative/path/to/an/assetfile.unitypackage",
  ],

  // standard assets - String Array
  "standardDependencies": [
    "Character",
    "Environment",
    "CustomStdAsset" // Self defined standard asset
  ],

  // Assets in u3d asset manager registry - Object
  "u3dDependencies": {
    "awesome-caribbean-tree-textures": "3.0.0" // version of asset
  }
}
```

Info: u3d asset manager registry does not exist yet!
