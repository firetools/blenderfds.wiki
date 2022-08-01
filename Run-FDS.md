> :information_source: Updated to BlenderFDS 6.0.x

This wiki page explains how to run a calculation of your FDS case,
estimate its duration, and visualize the results from Smokeview.

* [Check the FDS installation](#check-the-FDS-installation)
* [Run FDS from within BlenderFDS](#run-fds-from-within-blenderfds)
* [Estimate the required time](#estimate-the-required-time)
* [Visualize the results with Smokeview](#visualize-the-results-with-smokeview)
* [Configure the external commands](#configure-the-external-commands)

## Check the FDS installation

Before starting you need to double check that your computer is well configured to run FDS.
If you read along the [quickstart wiki page](quickstart),
and succesfully performed the [Run FDS solver step](quickstart#step-7-run-the-fds-solver)
then your computer is ready to go.

## Run FDS from within BlenderFDS

Open your blend file and select the case you want to run,
for example the `Example_case` Scene of the `example.blend` file.
If your blend file is not locally saved, save it because BlenderFDS needs an absolute reference
for the relative paths you may have configured.

Its `Case Directory` is specified in the `FDS Case Config` panel of the `Blender Scene` tab,
for example the `/home/egissi/example/` directory.
This is the destination directory where your case is being exported to,
and that will be filled with output files when you run FDS on it.

When you are ready to start, click on the `Run FDS` button in the `FDS` sidebar tab:
 * your `Example_case` case is exported to the `/home/egissi/my_fire/Example_case.fds` filepath, as if you had selected the `File > Export > NIST FDS` menu;
 * then an external command prompt is opened,
 * and FDS starts crunching the numbers of your `Example_case.fds` file there.

![](images/quickstart/bf_editor_3dviewport_sidebar_fds.png)

The new external command prompt is an asyncronous process, detached from Blender:
you can close the BlenderFDS application and FDS will keep running.
Look at the command prompt window for all information on the ongoing FDS process.

## Estimate the required time

Next to the `Run FDS` button in the `FDS` sidebar tab, there is a small hourglass button.
If you click on that BlenderFDS estimates the required time to completion for the ongoing calculation.
The estimation is based on the most recent time steps and how long it took to calculate them
on your hardware under current workloads.
So, better to wait until the simulated velocity field stabilises (eg. due to fire growth, ventilation)
to obtain a reasonable estimate.

## Visualize the results with Smokeview

Click on the `Open Smokeview` button in the `FDS` sidebar tab to run the Smokeview visualizer
installed on your computer on the current case.

## Configure the external commands

Work in progress (FIXME)