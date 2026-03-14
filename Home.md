# Core Architecture Overview

This page describes the foundational architecture of Planar Forge. The editor is designed to be schema-driven, allowing it to support all Infinity Engine resource types through a unified data model rather than custom code for each format.

The core architecture separates resource definitions, resource instances, and editor systems so that the editor remains extensible and maintainable as additional features are implemented.


***


## Design Goals

The architecture is built around several key principles:

**Schema-driven resources** — resource structures are defined by external schema files.

**Generic resource handling** — the editor treats CRE, ITM, SPL, ARE, etc. as instances of the same data model.

**Loose coupling between systems** — UI, importers, exporters, and dependency tracking interact through events rather than direct dependencies.

**Extensibility** — new resource types and field types can be added without modifying the core editor code.

## Core Concepts
### Schemas

Schemas define the **structure of a resource type**.

They describe:

* the resource type name
* the list of fields that exist on the resource
* the type of each field
* optional attributes describing additional metadata

Schemas are stored as **YAML** files and loaded at runtime.

Example Schema
```
name: CRE

fields:
  - name: nam
    type: strref

  - name: xp
    type: uint32

  - name: override_script
    type: resref
```

The schema loader converts this data into `Schema` and `Field` objects used by the editor.

This allows the editor to operate generically on resources without requiring hardcoded knowledge of their structure.

## Fields

A Field represents a single attribute in a schema definition.

Each field contains:

* **name** — the identifier used to access the field
* **type** — the field type used to interpret the data
* **attributes** — optional metadata defined in the schema

Attributes allow schema authors to extend field behavior without requiring additional properties in the `Field` class.

Possible uses for attributes include:

* default values
* enumeration mappings
* UI hints
* validation rules
* editor display configuration

## Field Type System

Schemas reference field types symbolically.

Rather than embedding parsing behavior directly in schemas, each field references a **registered field type**.

Examples include:

* uint32
* uint16
* strref
* resref
* enum

A registry called `FieldTypes` maintains a mapping between schema type names and their corresponding type implementations.

Example mapping:

```
uint32 → UInt32 FieldType
strref → StrRef FieldType
resref → ResRef FieldType
```

Field types define how a value is interpreted, validated, and eventually serialized.

This system allows the editor to support additional field types without modifying the schema loader or resource model.

## Resource Model

The `Resource` class represents an **instance of a schema**.

A resource contains:

* a reference to its schema
* a dictionary storing field values
* metadata describing the resource
* a `modified` flag indicating unsaved changes
* a listener system for change notifications

### Resource Metadata

Resources may include metadata such as:

* **name** — resource identifier
* **source** — origin file or container

### Example Resource Data
```
resource.values = {
    "name": 12345,
    "xp": 500,
    "override_script": "bandit"
}
```
### Accessing Resource Fields

Resources expose simple methods for reading and writing fields:

```
resource.get(field_name)
resource.set(field_name, value)
```

Dictionary-style access is also supported:

```
resource["xp"] = 500
xp = resource["xp"]
```

Schema validation ensures that only fields defined by the schema may be modified.


***


## Change Event System

Resources emit events whenever a field value changes.

This is implemented using a `ChangeEvent` object.

Each event contains:

* the resource that changed
* the field definition
* the previous value
* the new value

Listeners can subscribe to a resource to receive these events.

### Example
```
resource.add_listener(callback)
```

When a field changes, all listeners are notified.

This event system allows multiple editor subsystems to respond independently to changes.

Systems that will rely on these events include:

* editor UI inspectors
* undo/redo systems
* dependency graph updates
* validation systems

Using a dedicated event object allows additional metadata to be added later without breaking existing listeners.

***

Project Structure

The project is organized into several modules with clearly defined responsibilities.

```
planarforge/

    core/
        change_event.py
        resource.py
        resource_graph.py

    schemas/
        *.yaml

    importer/
        binary_reader.py
        resource_loader.py

    editor/
        inspector.py

    exporter/
        binary_writer.py
```

```core```

The core module contains the **runtime data model** used by all other systems.

This layer must remain independent from UI and file format implementations.

```schemas```

Contains schema definitions describing Infinity Engine resource structures.

```importer```

Handles reading Infinity Engine binary files and constructing `Resource` objects.

`editor`

Contains user interface components for viewing and editing resources.

`exporter`

Responsible for writing modified resources back to binary formats.

***

## Planned Architecture

The following systems will build on top of the current core architecture.

### Resource Manager

A centralized system responsible for:

* resource caching
* resolving resref references
* preventing duplicate loads
* managing project vs game resources

### Dependency Graph

Tracks relationships between resources.

Examples include:

* `CRE → ITM`
* `CRE → BCS`
* `DLG → SPL`

This allows the editor to understand how resources reference each other.

***

### Validation System

Field-level and resource-level validation based on schema rules.

***

### Undo / Redo System

Tracks changes using `ChangeEvent` objects and allows them to be reversed.

***

### Editor UI Framework

Dynamic UI generation driven by schema definitions.

***

## Summary

The current architecture establishes a **generic, schema-driven resource model** for Planar Forge.

By separating resource definitions, instances, and editor systems, the editor can support the full range of Infinity Engine resource types while remaining flexible and maintainable.

Future systems will build on top of this core to provide importing, editing, validation, and exporting capabilities.
