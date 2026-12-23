## Ore Vein Generation Configuration

Profiles are stored in `config/ore_veins/profiles/`. Each profile is a folder containing JSON files. The active profile is set in `config/ore_veins/server.toml` (field `profile`). Available profiles: `default`, `custom`, or any custom folder name you create.

Each profile folder contains JSON files with three types of objects.

| Type         | Folder                | Purpose                                                         | 
|--------------|-----------------------|-----------------------------------------------------------------|
| [**Specs**](types/Specs.md)     | `specs/`              | Abstract vein blueprint (base generation parameters)            |        
| [**Placers**](types/Placers.md)   | `placers/`            | Concrete vein (inherits a Spec and can override parameters)     |    
| [**Removals**](types/Removals.md)  | `removals/`           | Disables vanilla generation of specified ores                  |  


See profile `custom` for example:
```
config/
└── ore_veins/
    └── profiles/
        └── custom/
            ├── specs/
            ├── placers/
            └── removals/
```
PS Subfolders are allowed.
