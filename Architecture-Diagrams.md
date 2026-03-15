# Architecture Diagrams

## Class Interaction Diagram

```
SchemaLoader
   │
   │ loads YAML files → creates
   ▼
Schema ────────────────┐
 │ name                 │
 │ sections             │  ┌─────────> Section
 │ field_map ──────────┘  │ name
 │                        │ fields (Field[])
 │ get_field(name)        │ get_field(name)
 │ get_section(name)      │
 ▼                        │
Fields are iterated       ▼
over sections          Field
                         │
                         │ name, type_name
                         │ attributes
                         │ children (for nested structures)
                         │ type (resolved from FieldTypes registry)
                         ▼
                  Resource
                         │
                         │ Holds field values in .values dict
                         │ Reference to Schema
                         │ .set()/.get() for field access
                         │ Notifies ChangeEvent listeners on modification
                         ▼
                 BinaryParser
                         │
                         │ Uses BinaryReader to read bytes
                         │ Iterates over Schema sections and fields
                         │ Converts raw bytes → field values via Field.type.read()
                         │ Calls Resource.set() for each field
                         ▼
                 BinaryReader
                         │
                         │ Low-level byte reads (uint32, uint16, resref, strref, etc.)
                         │ Handles alignment, offsets, and decoding
                         ▼
                 (Underlying File/Stream)
```

### Notes on Flow

#### SchemaLoader → Schema → Section → Field
- Loads the schema YAML, constructs **Schema** objects containing **Sections**, which in turn hold **Fields**.  
- Each **Field** knows its type name; the `Field.type` is resolved later using **FieldTypes**.  

#### BinaryParser → Resource
- **BinaryParser** reads a file using **BinaryReader**.  
- It iterates through sections (`header`, `extended_header`, `feature_block`) and fields, reading each value.  
- Each value is set in a **Resource** instance, which knows its schema and can notify listeners.  

#### BinaryReader
- Provides primitives for reading integers, bytes, strings, resrefs, strrefs, and bitmasks.  
- Handles decoding and garbage-handling (e.g., returning `None` for empty or non-ASCII resref).  

#### Resource
- Stores the data read from the file, tracks changes (`modified`), and maintains field-level event notifications.  
- Provides convenient `get()` and `set()` access.

***

## UML Style Class Interaction Diagram

```
          ┌───────────────────┐
          │   SchemaLoader    │
          │------------------│
          │ +schemas: dict    │
          │ +load_all()       │
          │ +get(name)        │
          │ +resolve_types()  │
          └─────────┬────────┘
                    │
                    ▼
          ┌───────────────────┐
          │      Schema       │
          │------------------│
          │ +name             │
          │ +sections: list   │
          │ +field_map: dict  │
          │ +get_field(name)  │
          │ +get_section(name)│
          └─────────┬────────┘
                    │
                    ▼
          ┌───────────────────┐
          │     Section       │
          │------------------│
          │ +name             │
          │ +fields: list     │
          │ +field_map: dict  │
          │ +get_field(name)  │
          └─────────┬────────┘
                    │
                    ▼
          ┌───────────────────┐
          │      Field        │
          │------------------│
          │ +name             │
          │ +type_name        │
          │ +type (resolved)  │
          │ +attributes       │
          │ +children: list   │
          └─────────┬────────┘
                    │
                    ▼
          ┌───────────────────┐
          │     Resource      │
          │------------------│
          │ +schema           │
          │ +values: dict     │
          │ +modified         │
          │ +set()/get()      │
          │ +add_listener()   │
          │ +remove_listener()│
          └─────────┬────────┘
                    │
                    ▼
          ┌───────────────────┐
          │   BinaryParser    │
          │------------------│
          │ +schema           │
          │ +read(reader)     │
          │ +_read_section()  │
          └─────────┬────────┘
                    │
                    ▼
          ┌───────────────────┐
          │   BinaryReader    │
          │------------------│
          │ +read_uint32()    │
          │ +read_uint16()    │
          │ +read_byte()      │
          │ +read_resref()    │
          │ +read_strref()    │
          └─────────┬────────┘
                    │
                    ▼
          ┌───────────────────┐
          │ File / Stream     │
          └───────────────────┘
```

### Flow Description

- **SchemaLoader** loads all YAML schema files → produces **Schema** objects.  
- Each **Schema** contains multiple **Section** objects (`header`, `extended_header`, `feature_block`).  
- **Section** contains **Field** definitions, which know their type, attributes, and children.  
- **Resource** is created per file → stores values per **Field** and references its **Schema**.  
- **BinaryParser** reads the file using **BinaryReader**, iterating through sections and fields.  
- **BinaryReader** interprets bytes as integers, strings, resrefs, strrefs, etc., applying necessary decoding and validation.  
- Values are stored in **Resource**, which can notify listeners of changes.
