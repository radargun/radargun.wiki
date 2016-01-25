This document describes the stage namespaces introduced in RadarGun 3.0.

With more traits and different services, as well as with the number of stages growing the need to organize stages has come. Traditionally the whole benchmark was covered with one XML schema, stages using prefixes or postfixes to describe their target traits without any strict concept.

Plugins and reporters already use their XML schemas for configuration of services, and using XML namespaces is the XML-natural way to organize stages, too.

When XML schemas are generated, these all should end up in distribution directory in the _schema/_ subdirectory. For convenience, there's a directory symlink _schema_ in root project directory that points to this directory so that IDE can recognize the generated XSD as source.

## Essential namespaces
The root benchmark namespace is `urn:radargun:benchmark:VERSION`, with `benchmark` as the root element. This contains the `master`, `cluster`, `configuration`, `init`, `scenario`, `destroy`, `cleanup` and `reports` elements. Actually, the `init`, `destroy` and `cleanup` elements extend a type defined in the `urn:radargun:stages:core:VERSION` namespace, that contains all the basic stages not specific to particular service type, e.g. those related to service lifecycle, monitoring etc. Note that cache-like traits living in core in the past have been moved to separate module, _extensions/cache_.

When the benchmark does not contain the scenario directly but instead imports another file using `<scenario url="...">`, the target file should use the `urn:radargun:scenario:VERSION` namespace which has `scenario` as a root element.

Although you can use any namespace prefix, the convention is to use prefix `rg` for both `urn:radargun:benchmark:VERSION` and `urn:radargun:scenario:VERSION` since these two won't end up in the same file and describe similar elements (most notably the `repeat` element), and `urn:radargun:stages:core:VERSION` for the core stages.