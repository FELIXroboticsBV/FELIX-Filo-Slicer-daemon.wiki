> _this wiki is meant for developers and not for users_ 

### Request

Request json composes of `id` field, `cmd` field and `params` field.

- `id` : represents unique identifier for the request, client is responsible to provide the id to the server, thanks to this various requests can be easily identified.

- `cmd`: string with predefined commands such as `slice_status` or `slice`.

- `params`: arbitrary json object containing parameters for the request, server will attempt to extract the parameters from this embeded json object.

### Response

Similar to the request, response is returned in the standardised json format containing various fields.

- `id`: this id is referring ot the id of the request to which server is responding

- `code`: code of the response, `200`OK, `404`NOT FOUND etc.

- `data`: this can be thought of as a body of the response it provides client with data necessary to work with the results of the slicing procedure or model loading.

On error, `data` is omitted and `message` explains the problem.

**Response codes**

| code                 | meaning                                     |
| -------------------- | ------------------------------------------- |
| `ok`                 | command succeeded                           |
| `failed`             | command was valid but could not be executed |
| `not_found`          | requested resource does not exist           |
| `invalid_parameters` | `params` missing or malformed               |
| `busy`               | a slice is already running                  |

### Typical workflow

1. `load_model`: load and cache a mesh
2. `set_printer`: select the FELIX printer and nozzle
3. `set_filament`: select the filament and nozzle/syringe type
4. `set_process`: select the print quality
5. `slice`: start slicing in the background
6. `slice_status`: poll until `state` is `done`, `failed` or `canceled`

> `set_filament` and `set_process` depend on the selected printer. Send them again after every `set_printer`.

---

## Model loading and manipulation

### `load_model`

Loads a model file and caches it. The `path` is used as the model's ID in later commands.

| param  | type   | required | description                  |
| ------ | ------ | -------- | ---------------------------- |
| `path` | string | yes      | absolute path to STL/3MF/OBJ |

Request:

```json
{
  "id": 1,
  "cmd": "load_model",
  "params": { "path": "/home/user/models/cube.stl" }
}
```

Response:

```json
{
  "id": 1,
  "code": "ok",
  "message": "Successfully loaded the model !",
  "data": [
    {
      "name": "cube.stl",
      "bbox": { "min": [-10, -10, 0], "max": [10, 10, 20] }
    }
  ]
}
```

Errors: `invalid_parameters` (missing path, file not found, unreadable file), `failed` (file contains no objects).

### `add_instance`

Adds an instance (copy) of a loaded object to the plate.

| param       | type       | required | description                   |
| ----------- | ---------- | -------- | ----------------------------- |
| `model_key` | string     | yes      | key returned by `load_model`  |
| `transform` | 4×4 matrix | no       | transform of the new instance |

Without `transform`, the new instance copies the transform of the first instance, so it sits in the same spot. Move it with `set_transform`.

Request:

```json
{
  "id": 7,
  "cmd": "add_instance",
  "params": {
    "model_key": "/home/user/models/cube.stl",
    "transform": [
      [1, 0, 0, 50],
      [0, 1, 0, 50],
      [0, 0, 1, 0],
      [0, 0, 0, 1]
    ]
  }
}
```

Response:

```json
{
  "id": 7,
  "code": "ok",
  "message": "Successfully added an instance",
  "data": {
    "model_key": "/home/user/models/cube.stl",
    "instance": 1,
    "count": 2,
    "bbox_min": [40, 40, 0],
    "bbox_max": [60, 60, 20]
  }
}
```

`instance` is the index of the new instance and `count` is the total number of instances of this object. The bounding box is in plate coordinates.

Errors: `invalid_parameters` (missing or unknown `model_key`, malformed `transform`).

---

### `set_transform`

Sets the transform of one or more instances. All entries are checked first, so if any entry is invalid, nothing is changed. Transformation is retrieved from 4x4 world matrix that concatenates scale, translation and rotation into a single matix 

| param                   | type       | required | description                          |
| ----------------------- | ---------- | -------- | ------------------------------------ |
| `objects`               | array      | yes      | non-empty list of entries            |
| `objects[].model_key`   | string     | yes      | key returned by `load_model`         |
| `objects[].instance_id` | integer    | yes      | instance index, `0` is the first one |
| `objects[].transform`   | 4×4 matrix | yes      | new transform of the instance        |

Request:

```json
{
  "id": 8,
  "cmd": "set_transform",
  "params": {
    "objects": [
      {
        "model_key": "/home/user/models/cube.stl",
        "instance_id": 0,
        "transform": [
          [1, 0, 0, 100],
          [0, 1, 0, 100],
          [0, 0, 1, 0],
          [0, 0, 0, 1]
        ]
      }
    ]
  }
}
```

Response:

```json
{
  "id": 8,
  "code": "ok",
  "message": "Successfully set the transforms",
  "data": [
    {
      "model_key": "/home/user/models/cube.stl",
      "bbox_min": [90, 90, 0],
      "bbox_max": [110, 110, 20]
    }
  ]
}
```

`data` is in the same order as `objects`. The bounding boxes are in plate coordinates.

Errors: `failed` (empty or missing `objects`, unknown `model_key`, `instance_id` out of range, malformed `transform`).

---

### `remove_model`

Removes a loaded object from the plate, together with all of its instances. The `model_key` can no longer be used afterwards.

| param       | type   | required | description                  |
| ----------- | ------ | -------- | ---------------------------- |
| `model_key` | string | yes      | key returned by `load_model` |

For a file with several objects, only the object with that key is removed. The other objects from the same file (`<path>:<index>`) stay on the plate.

Request:

```json
{
  "id": 10,
  "cmd": "remove_model",
  "params": { "model_key": "/home/user/models/cube.stl" }
}
```

Response:

```json
{
  "id": 10,
  "code": "ok",
  "message": "Successfully removed the model",
  "data": {
    "model_key": "/home/user/models/cube.stl",
    "removed_instances": 2,
    "remaining_models": 0
  }
}
```

`removed_instances` is the number of instances that were removed with the object. `remaining_models` is the number of objects still on the plate.

Errors: `busy` (a slice is running), `invalid_parameters` (missing or unknown `model_key`), `failed` (object not found on the plate).

---

### `remove_instance`

Removes one instance of a loaded object. Removing the last instance removes the whole object, because an object without instances cannot be sliced.

| param         | type    | required | description                          |
| ------------- | ------- | -------- | ------------------------------------ |
| `model_key`   | string  | yes      | key returned by `load_model`         |
| `instance_id` | integer | yes      | instance index, `0` is the first one |

The instances after the removed one move down by one index. For example, removing instance `1` of three makes the old instance `2` the new instance `1`.

Request:

```json
{
  "id": 11,
  "cmd": "remove_instance",
  "params": { "model_key": "/home/user/models/cube.stl", "instance_id": 1 }
}
```

Response:

```json
{
  "id": 11,
  "code": "ok",
  "message": "Successfully removed the instance",
  "data": {
    "model_key": "/home/user/models/cube.stl",
    "instance": 1,
    "count": 1,
    "model_removed": false
  }
}
```

Response when the last instance is removed:

```json
{
  "id": 12,
  "code": "ok",
  "message": "Removed the last instance, model was removed from the plate",
  "data": {
    "model_key": "/home/user/models/cube.stl",
    "instance": 0,
    "count": 0,
    "model_removed": true
  }
}
```

`count` is the number of instances left. When `model_removed` is `true`, the `model_key` can no longer be used.

Errors: `busy` (a slice is running), `invalid_parameters` (missing or unknown `model_key`, `instance_id` out of range), `failed` (object not found on the plate).


---

## Slicing and printer configuration

### `set_printer`

Selects a FELIX system printer preset.

| param         | type   | required | description                        |
| ------------- | ------ | -------- | ---------------------------------- |
| `printer_key` | string | yes      | see table below                    |
| `nozzle_size` | number | yes      | nozzle diameter in mm, e.g. `0.35` |

| printer_key         | model            | nozzles (mm)                 |
| ------------------- | ---------------- | ---------------------------- |
| `felix_pro_3`       | FELIX Pro 3      | 0.25, 0.35, 0.50, 0.70       |
| `felix_pro_l_3`     | FELIX Pro L 3.0  | 0.25, 0.35, 0.50, 0.70       |
| `felix_pro_xl_3`    | FELIX Pro XL 3.0 | 0.25, 0.35, 0.50, 0.70       |
| `felix_tec_4`       | FELIX Tec 4      | 0.25, 0.35, 0.50, 0.70       |
| `felix_food_single` | Food (single)    | 0.50, 1.00, 2.00, 3.00, 4.00 |
| `felix_food_double` | Food (double)    | 0.50, 1.00, 2.00, 3.00, 4.00 |
| `felix_food_switch` | Food (switch)    | 0.50, 1.00, 2.00, 3.00, 4.00 |

Request:

```json
{
  "id": 2,
  "cmd": "set_printer",
  "params": { "printer_key": "felix_pro_3", "nozzle_size": 0.35 }
}
```

Response:

```json
{
  "id": 2,
  "code": "ok",
  "message": "Successfully set the printer",
  "data": {
    "printer": "FELIX Pro 3 0.35mm nozzle",
    "nozzle_size": 0.35,
    "bed": [
      [0, 0],
      [237, 0],
      [237, 244],
      [0, 244]
    ],
    "printable_height": 235
  }
}
```

Errors: `invalid_parameters` (missing/empty key, nozzle ≤ 0), `failed` (unknown key, no matching system preset).

---

### `set_filament`

Selects a FELIX system filament preset. The nozzle size is taken from the selected printer, so `set_printer` must be called first.

| param          | type    | required | description                                                                     |
| -------------- | ------- | -------- | ------------------------------------------------------------------------------- |
| `filament_key` | string  | yes      | see tables below                                                                |
| `nozzle_key`   | string  | yes      | nozzle material (plastic) or syringe type (food)                                |
| `extruder`     | integer | no       | extruder index, default `0` (`1` for the second extruder on Food Double/Switch) |

**Plastic printers** (`felix_pro_3`, `felix_pro_l_3`, `felix_pro_xl_3`, `felix_tec_4`)

| filament_key                | filament                 |
| --------------------------- | ------------------------ |
| `felix_premium_pla`         | FELIX Premium PLA        |
| `felix_petg`                | FELIX PETG               |
| `felix_flex`                | FELIX FLEX               |
| `felix_wood`                | FELIX Wood               |
| `formfutura_epla`           | FORMFUTURA ePLA          |
| `formfutura_titanx_abs`     | FORMFUTURA TitanX ABS    |
| `formfutura_apollox_asa`    | FORMFUTURA AppoloX ASA   |
| `formfutura_aquasolve_pva`  | FORMFUTURA Aquasolve PVA |
| `ultrafuse_abs_fusion_plus` | Ultrafuse ABS Fusion+    |

| nozzle_key       | nozzles (mm)           |
| ---------------- | ---------------------- |
| `brass`          | 0.35, 0.50             |
| `hardened_steel` | 0.25, 0.35, 0.50, 0.70 |

**Food printers** (`felix_food_single`, `felix_food_double`, `felix_food_switch`)

| filament_key      | `plastic` syringe (mm)       | `stainless_steel` syringe (mm) |
| ----------------- | ---------------------------- | ------------------------------ |
| `food_very_thin`  | 0.50, 1.00, 2.00, 3.00, 4.00 | 0.50, 1.00, 2.00, 3.00, 4.00   |
| `food_thin`       | 0.50, 1.00, 2.00, 3.00, 4.00 | 0.50, 1.00, 2.00, 3.00, 4.00   |
| `food_medium`     | 0.50, 1.00, 2.00, 3.00, 4.00 | 0.50, 1.00, 2.00, 3.00, 4.00   |
| `food_thick`      | –                            | 0.50, 1.00, 2.00, 3.00, 4.00   |
| `food_very_thick` | –                            | 1.00, 2.00, 3.00, 4.00         |

Request:

```json
{
  "id": 3,
  "cmd": "set_filament",
  "params": {
    "filament_key": "felix_petg",
    "nozzle_key": "hardened_steel",
    "extruder": 0
  }
}
```

Response:

```json
{
  "id": 3,
  "code": "ok",
  "message": "Successfully set the filament",
  "data": {
    "filament": "FELIX PETG Hardened Steel @ 0.35mm",
    "extruder": 0,
    "nozzle_size": 0.35,
    "filaments": ["FELIX PETG Hardened Steel @ 0.35mm"]
  }
}
```

`filaments` lists the filament of every extruder slot.

Errors: `invalid_parameters` (missing/empty key, bad or out-of-range `extruder`), `failed` (no printer set, unknown key, food/plastic mismatch, no matching system preset, filament not compatible with the printer).

---

### `set_process`

Selects a FELIX system process (print quality) preset. The nozzle size is taken from the selected printer, so `set_printer` must be called first.

| param         | type   | required | description     |
| ------------- | ------ | -------- | --------------- |
| `process_key` | string | yes      | see table below |

| process_key       | food printers (mm) | plastic printers (mm)  |
| ----------------- | ------------------ | ---------------------- |
| `super_fine`      | –                  | 0.25, 0.35             |
| `very_fine`       | –                  | 0.25, 0.35, 0.50       |
| `fine`            | all                | 0.25, 0.35, 0.50, 0.70 |
| `normal`          | all                | 0.25, 0.35, 0.50, 0.70 |
| `slightly_coarse` | –                  | 0.35, 0.50, 0.70       |
| `coarse`          | all                | 0.35, 0.50, 0.70       |
| `very_coarse`     | –                  | 0.50, 0.70             |
| `super_coarse`    | –                  | 0.70                   |

Request:

```json
{
  "id": 4,
  "cmd": "set_process",
  "params": { "process_key": "normal" }
}
```

Response:

```json
{
  "id": 4,
  "code": "ok",
  "message": "Successfully set the process",
  "data": {
    "process": "FELIX Plastic Normal @ 0.35mm",
    "layer_height": 0.2
  }
}
```

`layer_height` comes from the selected profile. The value above is only an example.

Errors: `invalid_parameters` (missing/empty key), `failed` (no printer set, unknown key, quality not available for this printer type, no matching system preset, process not compatible with the printer).

---

### `slice`

Starts slicing a cached model in the background. Returns immediately; use `slice_status` to follow progress.

| param        | type   | required | description                                 |
| ------------ | ------ | -------- | ------------------------------------------- |
| `modelPath`  | string | yes      | same `path` that was passed to `load_model` |
| `outputPath` | string | yes      | where the G-code will be written            |

Request:

```json
{
  "id": 3,
  "cmd": "slice",
  "params": {
    "modelPath": "/home/user/models/cube.stl",
    "outputPath": "/tmp/cube.gcode"
  }
}
```

Response:

```json
{
  "id": 3,
  "code": "ok",
  "message": "Successfully started to slice the model",
  "data": {
    "status": "slicing...",
    "process": "FELIX Plastic Standard @ 0.35mm",
    "filament": "FELIX PLA Brass @ 0.35mm"
  }
}
```

Errors: `busy` (slice already running), `failed` (model not loaded, no printer set, validation error).

---

### `slice_status`

Returns the state of the current or last slice. Takes no parameters.

Request:

```json
{ "id": 4, "cmd": "slice_status", "params": {} }
```

Response while slicing:

```json
{
  "id": 4,
  "code": "ok",
  "message": "Status check finished !",
  "data": { "state": "slicing", "percent": 45, "text": "Generating perimeters" }
}
```

Response when finished:

```json
{
  "id": 5,
  "code": "ok",
  "message": "Status check finished !",
  "data": {
    "state": "done",
    "percent": 100,
    "text": "",
    "gcode_path": "/tmp/cube.gcode"
  }
}
```

Response on failure:

```json
{
  "id": 6,
  "code": "ok",
  "message": "Status check finished !",
  "data": { "state": "failed", "percent": 30, "text": "...", "error": "..." }
}
```

`state` is one of: `idle`, `slicing`, `done`, `failed`, `canceled`.

---

## Querying Orca state 

### `get_state`

Retrieves information about the current state of the orca.

Takes no parameters

Request:

```json
{ "id": 4, "cmd": "get_state", "params": {} }
```

Response:

```json
{
  "code": 200,
  "data": {
    "filaments": ["FELIX PETG Hardened Steel @ 0.35mm", ""],
    "models": [
      "/home/simon/Desktop/FelixPrinter/FELIX-Filo-Slicer-deamon/src/daemon/client/assets/dino.stl"
    ],
    "num_extruders": 2,
    "printer": "FELIX Pro 3 0.35mm nozzle",
    "printer_key": "felix_pro_3",
    "process": "FELIX Plastic Normal @ 0.35mm"
  },
  "id": 6
}
```

