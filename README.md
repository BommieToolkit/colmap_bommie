```bash
pixi run ./colmap/bin/colmap feature_extractor \
    --image_path /home/alejandro/colmap_bommie/reconstruction_output/images \
    --database_path /home/alejandro/colmap_bommie/reconstruction_output/database.db \
    --ImageReader.single_camera_per_folder 1
```

```bash
pixi run ./colmap/bin/colmap rig_configurator \
    --database_path /home/alejandro/colmap_bommie/reconstruction_output/database.db \
    --rig_config_path /home/alejandro/colmap_bommie/rig_config.json
```

```bash
pixi run ./colmap/bin/colmap sequential_matcher --database_path /home/alejandro/colmap_bommie/reconstruction_output/database.db
``` 

```bash
#mkdir -p /home/alejandro/colmap_bommie/reconstruction_output/sparse
pixi run ./colmap/bin/colmap mapper \
    --database_path /home/alejandro/colmap_bommie/reconstruction_output/database.db \
    --Mapper.ba_refine_sensor_from_rig 0 \
    --Mapper.ba_refine_focal_length 0 \
    --Mapper.ba_refine_extra_params 0 \
    --image_path /home/alejandro/colmap_bommie/reconstruction_output/images \
    --output_path /home/alejandro/colmap_bommie/reconstruction_output/sparse \
    --Mapper.ba_use_gpu 1
```    

```bash
pixi run ./colmap/bin/colmap gui \
    --database_path /home/alejandro/colmap_bommie/reconstruction_output/database.db \
    --image_path /home/alejandro/colmap_bommie/reconstruction_output/images \
    --import_path /home/alejandro/colmap_bommie/reconstruction_output/sparse/0
``` 

```bash
pixi run ./colmap/bin/colmap model_converter \
	--input_path /home/alejandro/colmap_bommie/reconstruction_output/sparse/0 \
    --output_path /home/alejandro/colmap_bommie/reconstruction_output/sparse/0 \
    --output_type TXT
``` 

```bash
pixi run ./colmap/bin/colmap model_converter \
	--input_path /home/alejandro/colmap_bommie/reconstruction_output/sparse/0 \
    --output_path /home/alejandro/colmap_bommie/reconstruction_output/sparse/0/mesh.ply \
    --output_type PLY
``` 