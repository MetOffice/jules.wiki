# Background

JULES uses the tile approach for expressing subgrid heterogeneity. In short, this means that a small number of surface types are described (eg broadleaf tree, shrub, bare soil etc) and each gridbox has a fractional occupation of these, adding up to unity. This approach is computationally efficient and offers various advantages over the alternative 'mosaic' approach.

The data required to set JULES up in this regard comes from two sources, a **fraction ancillary** that describes the fractional coverage for each tile type, and a **parameters namelist** that describes the values to be used in the various processes represented by the model.

# The problem

Unfortunately, the way in which these two inputs are used, and how tiling is implemented throughout JULES is very unsafe, and difficult to work with. Problems include:
* Dump and diagnostic files are not self-describing. It is only working knowledge of the model (in standalone or UM mode) that ensure that, eg, tile 1 is broad leaf tree
* The namelits are very long (pftparm is ~100 lines), making them very tricky to work with
  * eg to add a new tile one typically resorts to copy/pasting into a spreadsheet to allow addition of interstitial columns
* There is no connection to ensure that the frac ancil and the parameter namelists are actually compatible
* There are know instances of hard-coding tile indices (notably UKCA) which somewhat compromises the separation of code and configuration
* Upgrade macros to add new parameters are brittle, only allowing upgrade of a limited range of suites
* The traceability of parameters namelists is challenging.
  * eg an accidental change to some parameter could easily be progagated around the entire community through sharing of suites, even when using the roses repository

# Proposed way forward

The crux of improving the user experience is replacement of the parameter namelist that describe tile properties. These are:
* List
* To
* Follow

JULES would need to be changed to read these values from a new file, the _tile parameter file_, with a new input along the lines of:

	
	ntile = 9
	fraction_file = /path/to/frac/file
	parameter_file = /path/to/parameter/file
	tile_short_names = 'BLT', 'NLT', ..., 'soil',...
	

Both the fraction and parameter files would have to have entries that match the short names. This would be checked at runtime. The parameter file would contain a number of entries along the line of

	
	short_name = 'BLT'
	long_name = 'Broadleaf Tree GL7'
	type = vegetation
	special_id = 101
	param1 = 0.123
	...
	paramn = 1.365
	

Special ID is intended to provide a means of doing very specific switching in the code. A tile type could have multiple special ID's.

Essentially, we are making a new ancillary file.

## Known challenges
* Tooling would need to be provided to extract namelists into external files
* Hard coding of tile index or tile ID, notably UKCA and MORUSES
* A workflow for publishing and storing the tile parameter files
* Choosing a format that works for all parent models (UM, JULES, LIS etc)
* Works for CABLE (should be fine)

## Alternative approaches

Do it like we do for soils, ie a spatially varying ancil.