gitbucket-plantuml-plugin [![Build Status](https://travis-ci.org/nus/gitbucket-plantuml-plugin.svg?branch=master)](https://travis-ci.org/nus/gitbucket-plantuml-plugin)
========
A GitBucket plugin that renders [PlantUML](http://plantuml.com/) diagrams.

This project is forked from and extends [nus/gitbucket-plantuml-plugin](https://github.com/nus/gitbucket-plantuml-plugin).

![screenshot01.png](screenshots/screenshot01.png "screenshot01.png")

Usage
-----
After the plug-in it's installed, just create files with one of the following extensions: ```*.pu```, ```*.puml``` or ```*.plantuml``` that contain the PlantUML specific block:
```
@startuml
Alice -> Bob: Hello
@enduml
```
GitBucket renders the diagram when you view the file in the repository.

Compatibility
-------------
Plugin version | GitBucket version
:--------------|:-----------------
1.8.x          | >= 4.48.y
1.7.x          | >= 4.37.y
1.6.x          | >= 4.32.y
1.5.x          | >= 4.29.y
1.4.x          | >= 4.25.y
1.3.x          | >= 4.13.y
1.2.x          | >= 4.12.y
1.1.x          | >= 4.11.y
1.0.x          | >= 4.10.y

Installation
------------
 - Download the latest plug-in JAR from [[Releases](https://github.com/nus/gitbucket-plantuml-plugin/releases)] and copy it to ```$GITBUCKET_HOME/plugins/```.
 - Restart GitBucket

Alternatively you can build the plug-in yourself from the sources like it's described below.

Building
----

### Version requirements

The project is built and tested with the following versions:

Component | Version | Notes
:---------|:--------|:-----
JDK | 17 or newer | GitBucket must also run on Java 17 or newer.
sbt | 1.9.7 | Pinned in `project/build.properties`.
Scala | 2.13.18 | Configured in `build.sbt`.
GitBucket | 4.48.0 | Version used to compile the plugin; see the compatibility table above.
sbt-gitbucket-plugin | 1.5.0 | Build plugin configured in `project/plugins.sbt`.
PlantUML | 1.2026.10 | Downloaded by `downloadPlantuml` as `lib/plantuml.jar` and bundled with the plugin.
ScalaTest | 3.0.8 | Test dependency configured in `build.sbt`.

Install JDK 17 or newer and sbt 1.9.7 before building. The Scala compiler version is selected by the project configuration.
 
### Build

Run the following command from the plugin repository root to download PlantUML and build the assembly:

```
sbt downloadPlantuml assembly
```

The plugin is built at `target/scala-2.13/gitbucket-plantuml-plugin-assembly-x.y.z.jar` and it should be copied to ```$GITBUCKET_HOME/plugins/``` directory.

### Test

Run the unit tests from the plugin repository root:

```
sbt downloadPlantuml test
```

Test reports are written to `target/test-reports/`.


License
----

   Copyright 2017 Yota Ichino
   Copyright 2026 hide-san-45

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.

Relating sofware license
----

This plugin contains PlantUML library which exists at `lib` directory.
The library licensed under the Apache License, Version 2.0.
