Here's an example of how to make a new simulation available within the bluesky testing environment:

In this example, we'll take the SRW CHX simulation, convert it to shadow and add the shadow sim to bluesky.

First open the NSLS-II CHX beamline in SRW and select the "Open as a New Shadow Simulation" from the cogwheel.

![x](https://user-images.githubusercontent.com/6516910/230447706-cec2ce0d-37ba-4ad8-b6b7-07683f8e398d.png)

Copy the simulation's unique simulation ID from the URL, in this example "1VwFM7fj".

Then download the simulation as a zip file using the "Export as ZIP" from the cogwheel. Open the zip file and extract out the sirepo-data.json file.

Then on jupyter open the ```NSLS-II/sirepo-bluesky/sirepo_bluesky/tests/SIREPO_SRDB_ROOT/user/testuser/shadow``` directory and create a new folder with the same name as the unique simulation ID.

![x](https://user-images.githubusercontent.com/6516910/230448614-35eae100-9f80-456a-88a4-10ae42025a51.png)

In that new folder, add the ```sirepo-data.json``` file which was extracted from the simulation ZIP file.

Now you are ready to use that sim in your bluesky notebooks. Be sure to name the shadow_det values using the names of the beamline elements in that simulation. In this case, the elements available are S0, S1, S2, CRL1, CRL2, KLA, KL, and S3. Be sure to set the sim_id value to the new sim id (in this example, "1VwFM7fj").

```python
%run -i ../../../examples/prepare_det_env.py

from sirepo_bluesky.shadow_detector import SirepoShadowDetector

shadow_det = SirepoShadowDetector(
    name="shadow_det",
    sim_id="1VwFM7fj",
    sim_report_type="default_report",
    sirepo_server="http://localhost:8000",
    root_dir="/tmp/sirepo-bluesky-data",
)

shadow_det.select_optic("S0")
shadow_det.create_parameter("horizontalSize")
shadow_det.create_parameter("verticalSize")
shadow_det.read_attrs = ["image", "mean"]
shadow_det.configuration_attrs = ["horizontal_extent", "vertical_extent", "shape"]

# change the size of the S0 aperture
shadow_det.active_parameters["S0_horizontalSize"].set(1.0)
shadow_det.active_parameters["S0_verticalSize"].set(1.0)
shadow_det.duration.kind = "hinted"

uid, = RE(bp.count([shadow_det]))
```

