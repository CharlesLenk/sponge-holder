# Sponge Holder

A holder for two standard size kitchen sponges, with cutouts to help them dry and a dish to catch drips. There's also a void in the the base, so weights can be added while printing to prevent tipping. For more about this design
and links to model files, see it on my website:
[Mostly Useful Stuff](https://mostlyusefulstuff.com/project/sponge-holder).

![](images/with_sponges.jpg)
|||
|-|-|
|![](images/print.jpg)|![](images/print_bottom.jpg)|

## Printing

This model is designed to be printed on a standard consumer grade FDM printer with a 0.4mm nozzle. Any standard filament can be used, but PLA is recommended because it's low cost and handles overhangs well.

If you want to add weight when printing this model, add a pause step before the top is added to the interior void:

![](images/bottom_void.jpg)

During this pause, place the weights you plan to use inside the print, then resume. Wheel weights for cars are an inexpensive option.

## Dimensions

- The sponge slot interior is `80mm` x `92mm` x `24mm` (H x W x D).
- The holder itself is `97mm` x `97mm` x `55.5mm` (H x W x D).
- The bottom void for weights is `8mm` x `72mm` x `30.5mm` (H x W x D).

## Models in this Project

|Image|Name|File|Description|
|-|-|-|-|
|![](images/holder_model.png)|`sponge_holder`|`sponge holder.scad`|The sponge holder.|

# Project Setup for Local Editing

Everything below this point is only relevant if you want to download this project and make edits.

## Cloning this Repository

This project uses a submodule for common SCAD code. If the submodule is not initialized, the `openscad-utilities`
directory will be empty, and the project won't render.

To get the submodule code when cloning, add the `--recurse-submodules` option to the clone command. For example:
> `git clone [Project URL] --recurse-submodules`

If you've already cloned the project, run this command in the project root to pull down the submodule:
> `git submodule update --init`

## Exporting Model Files

There are two options for exporting the models:

1. Through the provided [SCAD Export](https://github.com/CharlesLenk/scad-export) script.
2. Manually through the [OpenSCAD](https://openscad.org/) UI.

Using a version of OpenSCAD with the Manifold rendering engine enabled is recommended. Manifold renders the models many
times faster than the older CGAL engine, regardless of how you export this project.

### 1. Exporting with the Script

The `export.py` script depends on SCAD Export. To set up SCAD Export and run the script, follow the
[SCAD Export quick start guide](https://github.com/CharlesLenk/scad-export/wiki/1.-Usage#quick-start).

### 2. Exporting Manually

1. Open `export map.scad` in OpenSCAD. This is the file that's used by the export script, and has a reference to the
models in the project. For more advanced control over the model, or if no `export map.scad` exists in the project, the
project `.scad` files can be used instead.
2. Set `name` at the top of `export map.scad` to the model to export, for example `name = "example_model";`. The
available names are listed in the `if/else` block in the same file.
3. If the file has other variables at the top, such as a size, set those to the values you want.
4. Using OpenSCAD's menu options, render the model, then export it.
