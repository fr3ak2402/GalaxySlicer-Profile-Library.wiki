## The following prefixes have been set to name the file names as follows:

### **Printer family filenames:**
Printer family -> `{Printer manufacturer}.json`

### **Filament filenames:**
Generic filament (base) -> `{Printer manufacturer} Generic {filament type} @base.json`

Generic filament (nozzle diameter) -> `{Printer manufacturer} Generic {filament type} @{nozzle diameter} nozzle.json`

Vendor filament (base) -> `{Filament vendor} {filament type} @base.json`

Vendor filament (nozzle diameter) -> `{Filament vendor} {filament type} @{nozzle diameter} nozzle.json`

### **Printer machine filenames:**
Printer machine -> `{Printer manufacturer} {machine name}.json`

**Note:** The Model_ID in the machine file is set as follows -> {Printer manufacturer}-{machine name}
A few things have to be considered here, which I will show in examples

Printer machine nozzle (Single Extruder) -> `{Printer manufacturer} {machine name} ({nozzle diameter} nozzle).json`

Printer machine nozzle (Mixer, Dual, IDEX, Left, Right) -> `{Printer manufacturer} {machine name} ({nozzle diameter} nozzle) ({machine variant}).json`

### **Printer process filenames:**
Printer process -> `{layer height}mm {quality} @{Printer manufacturer} {machine name} ({nozzle diameter} nozzle).json`

### **Printer assets filenames:**
Printer thumbnail -> `{Printer manufacturer} {machine name}_cover.png (180x180) pixels`

Buildplate model -> `{Printer manufacturer}_{machine name}_buildplate_model.stl`

Buildplate texture (PNG) -> `{Printer manufacturer}_{machine name}_buildplate_texture.png`

Buildplate texture (SVG) -> `{Printer manufacturer}_{machine name}_buildplate_texture.svg`


Hotend model -> `{Printer manufacturer}_{machine name}_hotend.stl`

**If the printer is from a series or generation, the file will be named as follows:**

Hotend model -> `{Printer manufacturer}_{series name}_{gen number}_hotend.stl`

**Note:** This is only valid if the complete series and generation used the same hortend. Otherwise a separate hotend is created for each printer.

## Examples:

`Example Qidi:`

**Printer family filenames:**

`Qidi.json`

**Filament filenames:**

`Qidi Generic PLA.json`

`AddNorth ePLA.json`

**Printer machine filenames:**
`Qidi X-Max 3.json`

`Qidi X-Max 3 (0.4 nozzle).json`

`Qidi X-Max 3 (0.6 nozzle).json`

**Printer process filenames:**
`0.20mm Standard @Qidi Xmax3 (0.4 nozzle)`
`0.20mm Standard @Qidi Xmax3 (0.6 nozzle)`

**Printer assets filenames:**

`Qidi X-Max 3_cover.png`

`qidi_xmax3_buildplate_model.stl`

`qidi_xmax3_buildplate_texture.png`

`qidi_xseries_gen3_hotend.stl`

`Example Snapmaker:`

**Printer family filenames:**

`Snapmaker.json`

**Filament filenames:**

`Snapmaker Generic PLA @base.json`

`Snapmaker Generic PLA @0.4 nozzle.json`

`AddNorth ePLA @base.json`

`AddNorth ePLA @0.4 nozzle.json`

**Printer machine filenames:**

`Snapmaker J1.json`

`Snapmaker J1 (0.4 nozzle) (IDEX).json`

`Snapmaker J1 (0.6 nozzle) (IDEX).json`

**Printer process filenames:**

`0.20mm Standard @Snapmaker J1 (0.4 nozzle)`

`0.20mm Standard @Snapmaker J1 (0.6 nozzle)`

**Printer assets filenames:**

`Snapmaker J1_cover.png`

`snapmaker_j1_buildplate_model.stl`

`snapmaker_j1_buildplate_texture.png`

`snapmaker_j1_hotend.stl`

***

### **Model_ID:**

`Example Qidi:`

Qidi X-Max 3 -> `Qidi-XMax-3`

Qidi X-Max -> `Qidi-XMax`

Qidi X-CF Pro -> `Qidi-XCF-Pro`

`Example Snapmaker:`

Snapmaker J1-> `Snapmaker-J1`

Snapmaker A250-> `Snapmaker-A250`

Snapmaker A350-> `Snapmaker-A350`

`Example Creality:`

Creality Ender-3 S1 Pro-> `Creality-Ender3-S1-Pro`
