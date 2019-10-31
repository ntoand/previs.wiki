## You can import data to previs from local storage, a shared link or mytardis

### Local upload

- Select "Local upload" option
- Select a file or drag/drop a file to the dropzone

### Shared link

- Select "Shared link" option
- Paste a Google shared link. Please make sure that anyone can access data with the link.
- You need to provide the file extension for the shared file so that previs can process the file.

### Mytardis

- Select "Mytardis" option
- Access public mytardis data or your data with mytardis API key
- Browse to a dataset you want to import
- Click "import" button to start

### Upload using a python script

You can also upload data to previs using a python script
- Go to your profile page
- Generate an API key if you don't have one
- Download "previs-upload.py" file and use it to upload your data to previs

## previs accepts a variety of data types/formats:

| Format                | Volume | Mesh  | Pointcloud | Hi-res image |
| ------------------    |:------:|:-----:|:----------:|:------------:|
| Zip Archive (.zip)    |   ✅   |  ✅  |     ✅    |      ✅     |
| TIFF (.tif)           |   ✅   |       |         |      ✅     |
| Nifti (.nii, .nii.gz) |   ✅   |       |         |           |
| xrw (.xrw)            |   ✅   |       |         |           |
| LASer (.las, .laz)    |        |       |    ✅     |           |
| PLY (.ptx, .ply)      |        |       |    ✅     |           |
| Text (.xyz, .txt)     |        |       |    ✅     |           |
| Image (.jpg, .png)    |        |       |         |       ✅    |

**Note: previs does not allow uploading multiple files or a folder**

## Prepare your zip file to upload

### Volume

Sample data: [tiffstack-foot.zip](https://mivp-dws1.erc.monash.edu:3000/data/example/tiffstack-foot.zip) (image stack) and [foot-3d.tif](https://mivp-dws1.erc.monash.edu:3000/data/example/foot-3d.tif) (multi-dim tiff)

**Note: 16-bit data will be converted to 8-bit and rescaled**

- Create a directory to store slices **(no less than 5 slices)**
- Slices (images or DICOM files) are named in order (e.g. 0001.dcm, 0002.dcm, ...)
- Compress the directory into a zip file
- For example, a zip file contains a tiff image stack:
  - myvolume/
  - myvolume/0001.tif
  - myvolume/0002.tif
  - myvolume/0003.tif
  - myvolume/0004.tif

### Mesh

Sample data: [heart-bp3.0.zip](https://mivp-dws1.erc.monash.edu:3000/data/example/heart-bp3.0.zip) (BodyParts3D, (c) The Database Center for Life Science licensed under CC Attribution-Share Alike 2.1 Japan)

- A .zip file containing an object or scene made up of one or more .OBJ files
- Each directory in the .zip file will produce a group in your 3D scene (only one directory deep is supported)
- Group names come from their directory names; the names of mesh files are not important
- Material texture is supported. Name of material (.mtl) must match the name of OBJ file.
- Material file and texture images must be placed in the same directory of OBJ file
- Create a directory to store OBJ files
- Add subdirectories for each group, named as the group should be named (only a depth of one directory is currently supported)
- Add OBJ, MTL and images files to the appropriate group subdirectories
- Compress all subdirectories into one zip file
- Your zip should look something like this:
  - group1/
  - group1/first-mesh.obj
  - group1/first-mesh.mtl
  - group1/first-mesh-tex01.jpg (first-mesh.mtl has a reference to this file)
  - group1/other-mesh.obj
  - group2/
  - group2/another-mesh.obj
  - group3/
  - group3/yet-another-mesh.obj
  - group3/and-another-mesh.obj
- for best results in VR provide the Mesh in Meters

### Pointcloud

Sample data: [ripple.las.zip](https://mivp-dws1.erc.monash.edu:3000/data/example/ripple.las.zip)

- A Zip file contains a single .las, .laz, .ptx, .ply, .xyz, or .txt file (to reduce file size)

### High resolution image

- A Zip file contains one or more images **(no more than 5 images)**