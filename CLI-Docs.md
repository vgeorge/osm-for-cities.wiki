**DRAFT: This is a work in progress documentation for the command-line interface**

# `yarn cli <command>`

## `fetch-full-history`

### Description

This command downloads the full planet history PBF file from the OpenStreetMap server, filters it based on the [presets tags](https://github.com/vgeorge/osm-for-cities/blob/develop/config/presets.csv), and generates a history presets file. The generated file is used by the runner to extract data for the cities contexts.

### Frequency

This command needs to be run at least once when setting up the platform. It can be run again if the history file becomes outdated or if the presets tags change.

### Required volumes

- `local`: A temporary volume that should have enough space to accommodate the full history file (116GB in May 23). This volume can be removed after the job finishes.
- `presets-history-pbf`: A shared volume that will receive the generated presetshistory PBF file, which is used to generate output files.

## `update-presets-history`

### Description

This command downloads the daily replication files and applies them to the `presets-history-pbf` file. It checks the latest available day in the presets file and applies the next available day. It can run recursively to bring the history file up to the current day, for example, starting from a week ago.

### Frequency

This command should be run every day, preferably before running any other jobs.

### Required volumes

- `local`: A temporary volume where Osmium will write the updated preset history PBF file. Once the job finishes, the file should be moved to the `presets-history-pbf` volume.
- `presets-history-pbf`: A shared volume that will receive the updated presets history PBF file, which is used to generate output files.

## `context cities-of-brazil setup`

### Description

This command downloads the required polyfiles for extracting output files for Brazilian cities. It also creates the remote repository on the Gitea server.

### Frequency

This command needs to be run only once when adding the context to the platform.

### Required volumes

- `local`: temporary volume to expand files required to generate osmium configuration files
- `cities-of-brazil-config`: A persistent volume that stores the polyfiles and Osmium configuration files.

## `context cities-of-brazil update`

### Description

This command reads the preset history file, extracts the data for this context, and pushes the changes to the Gitea server. It can be run recursively until the current available day.

### Frequency

This command should be run every day.

### Required volumes

- `local`: A temporary volume where the remote repository for this context will be cloned. The output files from Osmium will be written to this volume before being pushed to the remote Git server.
- `cities-of-brazil-config`: A persistent volume that stores the polyfiles required by Osmium. This job will write the files to this volume.
