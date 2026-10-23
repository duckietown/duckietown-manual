```{seo}
:description: Instructions on how to install and run the Duckiematrix simulation environment for Duckietown.
:keywords: duckiematrix, installation, duckiematrix first steps, how to install the duckiematrix, how to run the duckiematrix, how to start the duckiematrix
```

```{needget}
- A working Duckietown Shell installation: [](setup-dts)
---
- A successful Duckiematrix installation

- Knowledge on how to start the Duckiematrix

- Knowledge of Duckiematrix optional features
```

(the-duckiematrix-first-steps)=
# Duckiematrix installation

The Duckiematrix automatically installs the first time it is run, so no explicit installation action is required.

```{important}
To use Duckiematrix, [install DTS 6.3.1 or later](setup-dts), run `dts update`, and select an `ente` profile. Duckiematrix is exclusive to Ente, including `ente-staging`. The [plan, grace-period, and computer-access rules](setup-dts-plans) apply.

Start Duckiematrix through `dts matrix run` and __keep that DTS command and its terminal running__ while using it. This applies to both the desktop and browser versions. The Engine checks access separately, including when launched without a Renderer. If you start it with `dts matrix engine run`, keep that command running too. If the Workspace starts the Renderer on the host, keep the host-side DTS process running as well.

DTS signs you in automatically using your configured Duckietown account. You do not need to log in again or enter your Duckietown token in Duckiematrix.
```

:::::{tab-set}

::::{tab-item} Ubuntu

To get started immediately, open a terminal, and run:

```shell
dts matrix run --standalone --embedded --map sandbox
```

::::

::::{tab-item} Duckietown Workspace

There are two ways to use the Duckiematrix from Workspaces:

1. (Better performance) If `dts` is installed on the host machine:

    Inside the Workspace, start the Engine with:

    ```shell
    dts matrix engine run --sandbox --verbose
    ```

    Then, inside the Workspace or on the host machine, start the Renderer with:

    ```shell
    dts matrix run
    ```

    ```{note}
    If you run this command inside the Workspace, the command is automatically delegated to the host machine, where it starts the native Renderer and connects it to the Engine running in the Workspace.

    To run the Linux version of the Duckiematrix on Windows, add `--os-family linux` to the above command.
    ```

2. (Broader compatibility) If `dts` is __not__ installed on the host machine, inside the Workspace, run:

    ```shell
    dts matrix run --standalone --sandbox --verbose --browser
    ```

    the Renderer will be run through the browser (WebGL).

    ```{note}
    For the WebGL version of the Duckiematrix, if the colors look desaturated, try a different browser.
    ```

<!--
(devcontainer-running-matrix-renderer)=
## Running the Duckiematrix

The procedure for running the Duckiematrix will be slightly different in this workflow. In short, you
will run the `Engine` and `Renderer` inside and outside the Dev Container, respectively.

To start the `Engine`, run the following command inside the Dev Container:

```shell
dts matrix engine run --sandbox --verbose
```

```{note}
If you are using the Duckiematrix in the context of an LX, [launch the engine with dts code instead](caveat-devcontainer-lx).
```

To start the `Renderer` and connect it to the `Engine` running inside the Dev Container, run the following command outside the Dev Container:

```shell
dts matrix run
```

```{note}
To run the Linux version of the Duckiematrix on Windows, add `--os-family linux` to the above command.
```

To run the WebGL (browser) version of the Duckiematrix, add the `--browser` flag to the above command or run the following command inside the Dev Container:

```shell
dts matrix run --standalone --sandbox --verbose --browser
```

```{include} ../../_includes/duckiematrix/webgl-browser-note.md
```

-->

::::
:::::

```{note}
After the Duckiematrix Renderer window opens, click on it and press <keyb>Enter</keyb> to enable keyboard interaction. Press <keyb>Esc</keyb> to release the mouse to desktop again.
```

(duckiematrix-how-to-start)=
## How to run the Duckiematrix

As seen above, the command to (install and) run the Duckiematrix is `dts matrix run`.

However, two additional pieces of information are required:

1. Where is the Engine running. Options are:

    - Locally (the preferred option for most use cases): Add the `--standalone` flag to the `matrix run` command.

    - Remotely: Read [](introduction-running-the-duckiematrix-using-a-remote-engine).

2. Which map to load. Options are:

    - Use a default map: [](introduction-duckiematrix-maps).

    - Create your own map: [](introduction-duckiematrix-custom-maps).

## Offline use and renewing access

Start Duckiematrix while connected to the internet on your registered computer. You can then restart it offline until your saved access expires, for at most 24 hours. Access may end sooner if your Duckietown token or qualifying plan expires, or the grace period ends. Keep DTS running during offline use too.

Download the approved Engine image before going offline, then add `--no-pull` to your launch command. This uses a saved approved image instead of requesting an update; it does not authorize a custom image or remove the access check. Source code and custom Engine images require separate staff or superuser development permission.

If Duckiematrix cannot start because of an access error, run `dts plan status` to check your account and computer registration. To renew access, connect to the internet and add `--renew-authorization` to your usual launch command. Your account must be eligible and the computer must be registered. For example:

```shell
dts matrix run --standalone --embedded --map sandbox --renew-authorization
```

For an Engine running separately, use:

```shell
dts matrix engine run --embedded --map sandbox --renew-authorization
```

```{warning}
If access ends or its DTS command closes, the Engine shuts down, even without a Renderer. This is not an emergency stop for a physical robot attached to the map; follow the robot's normal emergency-stop and safe-shutdown procedures.
```

(duckiematrix-optional-flags)=
## Common optional `run` flags

- `--help`: get a comprehensive list of optional flags with explanations of use.

- `--map`: followed by the path of a [customized map](introduction-duckiematrix-custom-maps).

- `--embedded`: use in conjunction with `--map` when using one of the [default maps](introduction-duckiematrix-maps). For example, you can run the `demo` map in an Engine with:

    ```shell
    dts matrix engine run --embedded --map demo
    ```

- `--no-tutorial`: by default, the Duckiematrix runs in _tutorial_ mode, where the key bindings are introduced at startup. Use this flag to disable this introduction. Note that relevant keyboard bindings can always be found though the "Settings" tab in the Renderer (bottom left of the screen).

- `--verbose`: provide a more detailed terminal output, useful for debugging in case of need.

- `--browser`: to run the browser (WebGL) version of the Duckiematrix, especially useful when using [Duckietown Workspaces](setup-devcontainer) on macOS or Windows OSs.

```{include} ../../_includes/duckiematrix/webgl-browser-note.md
```

(introduction-running-the-duckiematrix-using-a-remote-engine)=
## Using a Remote Engine

To run a __local Renderer__ and connect it to a __remote Engine__, specify the location of the Engine (as a hostname or IP address) using the `--engine` flag:

```shell
dts matrix run --engine ENGINE_HOSTNAME
```

```{note}
If you are using a [Duckietown Workspace](setup-devcontainer) and the Engine is running inside the Dev Container, you can run the command that starts the native Renderer inside or outside the Workspace, provided `dts` is installed on the host machine. When run inside the Workspace, the command is automatically delegated to the host machine.
```

In this case you do not need to specify a `map` since that was already specified when the Duckiematrix Engine
was initially run.

(introduction-duckiematrix-connect-db-to-remote-engine)=
### Attaching a Robot to a Remote Engine

When the Engine runs on another machine, attach either a physical or [virtual](dtmatrix-virtual-duckiebots) Duckietown robot to a Duckiematrix Entity by specifying the Engine's hostname or IP address:

```shell
dts matrix attach --engine ENGINE_HOSTNAME ROBOT_NAME ENTITY_NAME [--dreamwalk]
```

where:

- `ENGINE_HOSTNAME` is the hostname or IP address of the remote Engine.

- `ROBOT_NAME` is the hostname of the physical or virtual robot to attach.

- `ENTITY_NAME` is the name of the Duckiematrix Entity to which you are attaching `ROBOT_NAME`. A list of available Duckiematrix Entities can be found in the map configurations or more simply by clicking on the `Robots` tab at the bottom of a Duckiematrix Renderer window, and then looking at the `Name`.

- `--dreamwalk` is optional and applies only to physical robots.

To attach a robot to a local Engine, omit `--engine ENGINE_HOSTNAME`; `dts` determines a local address that the robot can reach.

```{figure} ../../_images/duckiematrix/introduction/01-Duckiematrix-entities.jpg
:name: fig:duckiematrix-splashscreen-1
:alt: Duckiematrix sandbox map splashscreen with highlighted Robots sections
:width: 70%

Find the available Duckiematrix Entity names by clicking on the "Robots" section
```

```{figure} ../../_images/duckiematrix/introduction/02-Duckiematrix-entities.jpg
:name: fig:duckiematrix-entity-name-example
:alt: Where to find Duckiematrix Entity names
:width: 70%

This map includes an Entity named `map_0/vehicle_0`; Entity names depend on the loaded map.
```

<!--
#### Example uses of `dts matrix run`

- Attach a virtual robot to a local engine.

- Attach a physical robot to a local engine.

- Attach a virtual robot to a remote engine.

- Attach a physical robot to a remote engine.

```{todo}
add commands to attach virtual and physical robots using the `--dreamwalk` flag
```
-->

(introduction-duckiematrix-maps)=
## Duckiematrix maps

With respect to the map, you can choose to either define your own map and tell the Duckiematrix where to find it
on the file system, or you can choose to use one of the default maps that are provided by including the `--embedded` flag.

The default maps are named:

- `sandbox` : 5x5 tiles map with 4x 3-way intersections, traffic lights, demo traffic signs, watchtowers, one DB21 Duckiebot and garage for calibrations.

```{figure} ../../_images/duckiematrix/introduction/duckiematrix-map-sandbox.jpg
:name: dm-map-sandbox
:alt: Bird eye overview of Duckiematrix "sandbox" map
:width: 70%

The default `sandbox` map.
```

- `demo`: same map layout and content as `sandbox` map, but including multiple Duckiebots (DB21, DB19), night-day cycle, and ornamental moving duckies.

```{figure} ../../_images/duckiematrix/introduction/duckiematrix-map-demo.jpg
:name: dm-map-demo
:alt: Bird eye overview of Duckiematrix "demo" map
:width: 70%

The default `demo` map includes multiple Duckiebots and night-day cycle.
```

- `empty`: empty map (only grass)

```{figure} ../../_images/duckiematrix/introduction/duckiematrix-map-empty.jpg
:name: dm-map-empty
:alt: Bird eye overview of Duckiematrix "semptyandbox" map
:width: 70%

The default `empty` map.
```

- `intersections`: same map layout as `sandbox`, but with one intersection having traffic signs arranged according to the appearance specifications. Good map for testing intersection navigation agents.

```{figure} ../../_images/duckiematrix/introduction/duckiematrix-map-intersections-1.jpg
:name: dm-map-intersections-bird-eye
:alt: Bird eye overview of Duckiematrix "intersection" map
:width: 70%

The default `intersections` map.
```

```{figure} ../../_images/duckiematrix/introduction/duckiematrix-map-intersections.jpg
:name: dm-map-intersections-pov
:alt: Duckiebot point of view in Duckiematrix "intersection" map
:width: 70%

The default `intersections` map from a Duckiebot's point of view.
```

- `loop`: 3x3 tiles minimal road loop; the smallest legal Duckietown. One DB21 Duckiebot on the track.

```{figure} ../../_images/duckiematrix/introduction/duckiematrix-map-loop.jpg
:name: dm-map-loop
:alt: Bird eye overview of Duckiematrix "loop" map
:width: 70%

The default `loop` map: the minimal Duckietown.
```

<!--
It would be good to provide more details about these maps here.
-->

In summary, `dts matrix run --standalone --embedded --map sandbox` does the following:

1. Downloads and installs the latest version of the Duckiematrix if it is not already installed.

2. Starts it on your local machine and loads the `sandbox` map.

{{ dt_workspace_matrix_standalone_note.format(dt_workspace_note_prefix) }}

(introduction-duckiematrix-custom-maps)=
### Using a Custom Map

The [Duckiematrix map](dtmatrix-maps) loaded in the Engine can be locally defined. To learn how to create a compliant map read: [creating Duckiematrix compliant maps](dtmatrix-map-customization). This map can then be loaded by omitting the `--embedded` flag and specifying the path:

```shell
dts matrix run --standalone --map PATH_TO_MAP
```

{{ dt_workspace_matrix_standalone_note.format(dt_workspace_note_prefix) }}
