
### Current Party
```dataview
TABLE class as "Class", role as "Role", type as "Status", Nation as "Home Nation", town as "Home Town"
WHERE type = "In The Party"
SORT number(split(file.name, "\.")[0]) ASC
```

### All Group Members
```dataview
TABLE class as "Class", role as "Role", type as "Status"
WHERE type = "Travelling" or type = "Dead" or type = "In The Party" or type = "Left" or type = "Missing"
```

### Sessions

```button
name New Session
type note(Session) template
action New Session
templater true
folder Session Notes
prompt false
```

```meta-bind-button
label: Create New Session
icon: ""
style: primary
class: ""
cssStyle: ""
backgroundImage: ""
tooltip: ""
id: NewSession
hidden: false
actions:
  - type: command
    command: templater-obsidian:create-new-note-from-template
  - type: command
    command: workspace:edit-file-title

```

```dataview
TABLE part as "Part", Summary
From "Session Notes"
SORT number(split(file.name, "\.")[0]) DESC
```
