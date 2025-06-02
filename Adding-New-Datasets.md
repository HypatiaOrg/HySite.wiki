When adding in a new dataset, the datafile itself goes under `abundance_data/new_data/` while the information about the new data is under `reference_data/new_catalogs_file.csv`.

There are a number of flags when adding in a new dataset: <br />
`verbose`: View information about the file as its getting processed. There will be similar messages as when the full database is run. Good to leave on.<br />
`reset_catalogs`: When all of the catalogs need to be reprocessed due to a major system change. Rarely used.<br />
`add_norm`: Add a new solar normalization, which only needs to be run one time, multiple times overwrites the previous entry. With the current set up, you cannot add in a new normalization and insert the dataset at the same time. Used frequently.<br />
`uniquify`: Separates the files into multiple version when one star is measured multiple times. Good to leave on.<br />
`do_exo`: Process the NEA host stars. Usually off.<br />
`test_catalog`: Go through the entire process of adding in a file without adding the data into the main repository, so the numbers can be verified. Used frequently.<br />
`insert_new`: Insert the new catalog. Cannot be `True` at the same time as `test_catalog`.

## Standard Process for New Datasets
* Copy file to `new_data/`. 
* Update information in `new_catalogs_file.csv`. Example: `nameXX,Name et al. (20XX),normYY`.
* Give the datafile a last check for ionization states, NLTEs, header notation, etc.
* Check `New Catalog Information` GoogleSheet for solar normalization. Format it for `add_norm`.
* Run with `test_catalog` and `add_norm` (if applicable) set to `True`. Verify abundance information. **Note:** If you run `uniquify` while testing and there are duplicates, the date will keep getting appended to the file name. This change occurs in `new_catalogs_file` to homogenize the imported data, so go there to remove extra dates.
* Run again with `test_catalog` and `add_norm` to `False` and `insert_new` to `True`.
* When the dataset is run correctly, the verbose information will make that clear. Type "true", "yes", 'y' to continue.
![Screenshot 2025-05-26 at 4 15 38 PM](https://github.com/user-attachments/assets/0cd5b3f6-19df-4400-b3e3-b1e7cb9f5137)
* The final information will indicate the filename update and the total number of stars imported.
![Screenshot 2025-05-26 at 4 16 39 PM](https://github.com/user-attachments/assets/3dbf37f7-f46b-4013-98bb-6e65d0d8ca51)
Once the data is successfully imported into the repository, the original file will be moved into `abundance_data`. A copy will be created that  has information added into the header, a `simbad_id` column added with the SIMBAD default name, the original star name column will be renamed to `original_name`, and the file will be appended with `_raw_date`. The `new_catalogs_file.csv` file will be deleted except for the header and the `new_data` directory will empty.

