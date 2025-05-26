When adding in a new dataset, the datafile itself goes under `abundance_data/new_data/` while the information about the new data is under `reference_data/new_catalogs_file.csv`. 

There are a number of flags when adding in a new dataset: `verbose`, `reset_catalogs`, `add_norm`, `uniquify`, `do_exo`, `test_catalog`, and `insert_new`:
`verbose`: View information about the file as its getting processed. There will be similar messages as when the full database is run. Good to leave on.
`reset_catalogs`: When all of the catalogs need to be reprocessed due to a major system change. Rarely used.
`add_norm`: Add a new solar normalization, which only needs to be run one time, multiple times overwrites the previous entry. Used frequently.
`uniquify`: Separates the files into multiple version when one star is measured multiple times. Good to leave on.
`do_exo`: Process the NEA host stars. Usually off.
`test_catalog`: Go through the entire process of adding in a file without adding the data into the main repository, so the numbers can be verified. Used frequently.
`insert_new`: Insert the new catalog. Cannot be `True` at the same time as `test_catalog`.

