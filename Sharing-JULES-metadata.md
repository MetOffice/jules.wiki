# Background

A number of Met Office Science Repository Service (MOSRS) [tickets](https://code.metoffice.gov.uk/trac/jules/query?status=approved&status=assigned&status=closed&status=code_review&status=committed&status=in_progress&status=new&status=sci%2Ftech_review&keywords=~metadata+consolidation&col=id&col=summary&col=status&col=owner&col=type&col=priority&col=milestone&order=milestone) dealt with the consolidation of metadata between the UM and JULES since 2017 as well as the following talks at JULES Science meetings:

* [Meta data consolidation in rose suites for JULES](https://jules.jchmr.org/sites/default/files/2023-07/20180904_maggiehendry_tue2.2.pdf) 4-6th September 2018, Harper Adams University (HAU) and the Birmingham Institute of Forest Research (BIFoR).
* [An update on urban plans and making JULES friendly](https://jules.jchmr.org/sites/default/files/2023-07/2_JULES_meeting_MHhendry.pdf) 22-23rd July 2019, Univ. Edinburgh.

The infrastructure now exists to allow the JULES metadata to be largely be identical regardless of the parent model (standalone, UM or LFRic). This allows the majority of JULES metadata to be shared and exist in one place in the JULES repository [**rose-meta/jules-shared**](https://github.com/MetOffice/jules/tree/main/rose-meta/jules-shared) and imported to the parent model metadata. As a result of historical differences there are still a large number of differences between the parent model metadata and work is continuing to consolidate and migrate metadata to [**rose-meta/jules-shared**](https://github.com/MetOffice/jules/tree/main/rose-meta/jules-shared). Even though we have been working towards the scenario where metadata can be identical there are cases where there does genuinely need to be a difference for example, where the item doing the triggering belongs in the parent model (e.g. UM or LFRic) and should not be shared with JULES or vice versa, which prevents the metadata from actually being identical. The framework also accounts for these genuine differences by allowing amendments in the parent metadata so the bulk of the metadata can still be shared.

The shared metadata only needs to be changed once in the JULES repository, leading to a reduction in admin overheads and undesirable divergence making it more robust. There are also scientific benefits. The science pull through becomes a simpler process and offline equivalent runs can be easily created as the JULES section of the **rose-app.conf** file in whatever parent model can then be directly transferred to a JULES suite. The `l_parent_model` switch via the metadata automatically triggers off any unavailable options and the validator macro via `fail-if`/`warn-if` will suggest other changes to make.

Please see the [project tracker](https://github.com/orgs/MetOffice/projects/577).

# Shared metadata structure

The metadata for each JULES namelist has a separate metadata directory and each file is imported into a parent metadata file. This makes metadata files more manageable in size, easier to share between components and the ownership of the metadata more transparent for code management purposes.

The metadata directory structure in each repository is descibed in the following sections. This is a snapshot of the current status at the time this wiki was updated (including the changes associated with [PR:#155](https://github.com/MetOffice/jules/pull/155)).

## [JULES](https://github.com/MetOffice/jules/tree/main/rose-meta) repository

### **jules-shared**
This is a list of the shared namelists that have been migrated:

	rose-meta/jules-shared/jules-deposition/HEAD
	rose-meta/jules-shared/jules-deposition-species/HEAD
	rose-meta/jules-shared/jules-deposition-species-specific/HEAD
	rose-meta/jules-shared/jules-hydrology/HEAD (partial)
	rose-meta/jules-shared/jules-irrig/HEAD
	rose-meta/jules-shared/jules-model-environment/HEAD
	rose-meta/jules-shared/jules-nvegparm/HEAD
	rose-meta/jules-shared/jules-overbank/HEAD
	rose-meta/jules-shared/jules-pftparm/HEAD
	rose-meta/jules-shared/jules-radiation/HEAD (partial)
	rose-meta/jules-shared/jules-red/HEAD
	rose-meta/jules-shared/jules-rivers/HEAD
	rose-meta/jules-shared/jules-sea-seaice/HEAD
	rose-meta/jules-shared/jules-snow/HEAD (partial)
	rose-meta/jules-shared/jules-soil-biogeochem/HEAD
	rose-meta/jules-shared/jules-soil-ecosse/HEAD
	rose-meta/jules-shared/jules-soil/HEAD (partial)
	rose-meta/jules-shared/jules-surface/HEAD
	rose-meta/jules-shared/jules-surface-types/HEAD (partial)
	rose-meta/jules-shared/jules-temp-fixes/HEAD
	rose-meta/jules-shared/jules-urban/HEAD
	rose-meta/jules-shared/jules-vegetation/HEAD (partial)
	rose-meta/jules-shared/jules-water-resources/HEAD
These files are imported into parent metadata files, which exist in the JULES repository to keep all JULES related metadata together and reduce the need for changes in other respositories. These parent metadata files are then imported into the parent repositories. The aim is for the majority of the metadata to reside in **jules-shared** with only import statements and required amendments in the parent files. As more metadata is migrated to **jules-shared**, the need for amendments should reduce. Some are still in a state of partial migration as these are also imported to LFRic apps where they are used in the build to generate the module for the namelist including the namelist reading routines.

### **jules-standalone**
The JULES standalone parent metadata file is:

	rose-meta/jules-standalone/HEAD/rose-meta.conf

which contains

	###############################################################################
	# This is the "standalone" flavour of the JULES metadata
	###############################################################################
	# This should only contain:
	# * Import statements from jules-shared.
	# * JULES specific amendments to the imported metadata.
	# The majority of the metadata should be under rose-meta/jules-shared.
	#
	# Please see https://github.com/MetOffice/jules/wiki/Sharing-JULES-metadata
	###############################################################################

	import=jules-shared/jules-deposition/HEAD
		  =jules-shared/jules-deposition-species/HEAD
		  =jules-shared/jules-deposition-species-specific/HEAD
		  =jules-shared/jules-hydrology/HEAD
		  =jules-shared/jules-irrig/HEAD
		  =jules-shared/jules-model-environment/HEAD
		  =jules-shared/jules-nvegparm/HEAD
		  =jules-shared/jules-overbank/HEAD
		  =jules-shared/jules-pftparm/HEAD
		  =jules-shared/jules-radiation/HEAD
		  =jules-shared/jules-red/HEAD
		  =jules-shared/jules-rivers/HEAD
		  =jules-shared/jules-snow/HEAD
		  =jules-shared/jules-soil/HEAD
		  =jules-shared/jules-soil-biogeochem/HEAD
		  =jules-shared/jules-soil-ecosse/HEAD
		  =jules-shared/jules-surface/HEAD
		  =jules-shared/jules-surface-types/HEAD
		  =jules-shared/jules-temp-fixes/HEAD
		  =jules-shared/jules-urban/HEAD
		  =jules-shared/jules-vegetation/HEAD
		  =jules-shared/jules-water-resources/HEAD

Followed by any standalone amendments including standalone IO namelists.

### **jules-um**
The JULES-UM parent metadata file is:

	rose-meta/jules-um/HEAD/rose-meta.conf

which contains

	###############################################################################
	# This is the UM flavour of the JULES metadata
	###############################################################################
	# This should only contain:
	# * Import statements from jules-shared.
	# * UM specific amendments to the imported metadata.
	# The majority of the metadata should be under rose-meta/jules-shared.
	#
	# This file is imported by um-atmos in the UM repository.
	#
	# Please see https://github.com/MetOffice/jules/wiki/Sharing-JULES-metadata
	###############################################################################
	
	import=jules-shared/jules-deposition/HEAD
		  =jules-shared/jules-deposition-species/HEAD
		  =jules-shared/jules-deposition-species-specific/HEAD
		  =jules-shared/jules-hydrology/HEAD
		  =jules-shared/jules-irrig/HEAD
		  =jules-shared/jules-model-environment/HEAD
		  =jules-shared/jules-nvegparm/HEAD
		  =jules-shared/jules-overbank/HEAD
		  =jules-shared/jules-pftparm/HEAD
		  =jules-shared/jules-radiation/HEAD
		  =jules-shared/jules-red/HEAD
		  =jules-shared/jules-rivers/HEAD
		  =jules-shared/jules-snow/HEAD
		  =jules-shared/jules-soil/HEAD
		  =jules-shared/jules-soil-biogeochem/HEAD
		  =jules-shared/jules-surface/HEAD
		  =jules-shared/jules-surface-types/HEAD
		  =jules-shared/jules-temp-fixes/HEAD
		  =jules-shared/jules-urban/HEAD
		  =jules-shared/jules-vegetation/HEAD
		  =jules-shared/jules-water-resources/HEAD

Followed by any UM specific amendments.

### **jules-lfric**
The JULES LFRic apps parent metadata file is:

	rose-meta/jules-lfric/HEAD/rose-meta.conf

contains

	##############################################################################
	# This is the LFRic flavour of the JULES metadata
	###############################################################################
	# This should only contain:
	# * Import statements from jules-shared.
	# * LFRic specific amendments to the imported metadata.
	# The majority of the metadata should be under rose-meta/jules-shared.
	#
	# This file is imported by jules-lsm in the LFRic apps repository.
	#
	# Please see https://github.com/MetOffice/jules/wiki/Sharing-JULES-metadata
	###############################################################################
	
	import=jules-shared/jules-hydrology/HEAD
		  =jules-shared/jules-nvegparm/HEAD
		  =jules-shared/jules-pftparm/HEAD
		  =jules-shared/jules-radiation/HEAD
		  =jules-shared/jules-sea-seaice/HEAD
		  =jules-shared/jules-snow/HEAD
		  =jules-shared/jules-soil/HEAD
		  =jules-shared/jules-surface/HEAD
		  =jules-shared/jules-surface-types/HEAD
		  =jules-shared/jules-urban/HEAD
		  =jules-shared/jules-vegetation/HEAD

Followed by any LFRic apps specific amendments.

## [LFRic apps](https://github.com/MetOffice/lfric_apps/tree/main/interfaces/jules_interface/rose-meta) repository
The LFRic apps repository contains the LFRic apps JULES Land Surface Model interface metadata 
	
	interfaces/jules_interface/rose-meta/jules-lsm/HEAD

which contains

	###############################################################################
	# JULES metadata structure:
	# - jules-lsm   = LFRic-JULES interface metadata not relevant to JULES
	#                 repository.
	#               = Imports jules-lfric.
	#
	# jules-lfric is imported from the JULES repository
	#
	# Please see https://github.com/MetOffice/jules/wiki/Sharing-JULES-metadata
	###############################################################################

	import=jules-lfric/HEAD

and metadata related to the LFRic apps JULES interface. JULES related metadata should not be added to this file and should be added to **jules-lfric** in the JULES repository.		

## [UM](https://github.com/MetOffice/um/tree/main/rose-meta/um-atmos/HEAD) repository
The UM repository contains the UM atmosphere metadata:
	
	rose-meta/um-atmos/HEAD/rose-meta.conf

which contains

	###############################################################################
	# UM metadata - Please do not add JULES metadata here
	#
	# jules-um is imported from the JULES repository
	#
	# Please see https://github.com/MetOffice/jules/wiki/Sharing-JULES-metadata
	###############################################################################

	import=jules-um/HEAD

## What goes where?

### What's in **jules-shared**?

All metadata that can be shared with LFRic can reside in **jules-shared**.
	
	compulsory=     # true for all namelist variables, false for derived variables
	description=    # For all variables
	fail-if=        # Required for rose metadata checking
	ns=             # Namepsace
	range=          # For integer/real types
	sort-key=       # For ordering an option within its namespace (see convention below)
	title=          #
	trigger=        # Add if any other panels/namelists/variables etc are dependent on this variables settings
	type=           # Required for all namelist variables except enumerators
	url=            # Link to JULES online documentation
	warn-if=        # Required for rose metadata checking
	
A major advantage of LFRic, which cuts down on duplication and the overheads of adding a new scheme, is the introducton of a _configurator_ tool to auto generate Fortran namelist loading modules, instead of the user having to write them, which is currently the case in JULES & the UM. This requires extra properties, used by the configurator, but not by Rose so they need to be user ignored (`!`). These are as follows with short description of their purpose to allow them to be recognised.
	
	!bounds=        # Required if "length=:" present and you wish to use another variable to specify the length dimension 
	!enumeration=   # Required for enumeration variables, `Note:` This will flag the variable as an enumeration, not the value, set it to true to be consistent with rest of metadata 
	!expression=    # Required for derived variables
	!kind=          # Set to default if omitted, only used when type != character
	!string_length= # Set to default if omitted, only used when type == character
	
These can happily reside in the **jules-shared** directory as they are ignored by Rose so you will see them in **jules-shared** files, although JULES does not use them yet. Please see the following extract from [rose-meta/jules-shared/jules-vegetation/HEAD/rose-meta.conf](https://github.com/MetOffice/jules/blob/main/rose-meta/jules-shared/jules-vegetation/HEAD/rose-meta.conf) as an example:
	
	[namelist:jules_vegetation]
	compulsory=true
	description=Options for vegetation parametrisations
	ns=namelist/JULES Science Settings/jules_vegetation
	sort-key=Section-A12b
	title=Vegetation options
	url=http://jules-lsm.github.io/latest/namelists/jules_vegetation.nml.html
	
	[namelist:jules_vegetation=can_rad_mod]
	compulsory=true
	description=Vegetation canopy radiation model
	!enumeration=true
	sort-key=Panel-I13
	trigger=namelist:jules_vegetation=ilayers: 4,5,6;
		   =namelist:jules_pftparm=knl_io: 6;
	url=http://jules-lsm.github.io/latest/namelists/jules_vegetation.nml.html#JULES_VEGETATION::can_rad_mod
	value-titles=1: Single canopy layer,
	            =4: Multi-layer two stream approach,
	            =5: Multi-layer with Sunfleck penetration and sunlit and shaded leaves,
	            =6: Multi-layer with exponential decline in leaf N
	values=1,4,5,6
	widget[rose-config-edit]=cylc8_compat.ComboBoxValueWidget

	[namelist:jules_vegetation=l_limit_canhc]
	compulsory=true
	description=Logical for capping vegetation canopy areal thermal heat capacity
	!kind=default
	sort-key=Panel-I04
	type=logical
	url=http://jules-lsm.github.io/latest/namelists/jules_vegetation.nml.html#JULES_VEGETATION::l_limit_canhc
	
	[namelist:jules_vegetation=l_spec_veg_z0]
	compulsory=true
	description=Logical switch for setting explicit vegetation roughness lengths
	!kind=default
	sort-key=Panel-I05
	trigger=namelist:jules_pftparm=dz0v_dh_io: .false.;
		   =namelist:jules_pftparm=z0v_io: .true.;
	type=logical
	url=http://jules-lsm.github.io/latest/namelists/jules_vegetation.nml.html#JULES_VEGETATION::l_spec_veg_z0
	

### What's in **jules-standalone**, **jules-lfric** or **jules-um**?

These are the main metadata files for the JULES parent models. They contain:
1. Import statements for the shared files.
1. Everything specific to the parent model related to the JULES repository, for example I/O.
1. Everything that cannot be shared i.e. required amendments for example [values](#values), some [triggers](#triggers).
1. Everything that has not yet been shared.

Using the `jules_vegetation` namelist as an example, the parent specific entries for these are:

#### **jules-standalone**
There no amendments for JULES standalone necessary for the `jules_vegetation` example.

#### **jules-lfric**
	
	[namelist:jules_vegetation=can_rad_mod]
	trigger=namelist:jules_pftparm=knl_io: 'six';
	values='one','four','five','six'
	
	[namelist:jules_vegetation=l_spec_veg_z0]
	trigger=namelist:jules_pftparm=z0v_io: .true.;
    	   =namelist:stochastic_physics=rp_lsfc_z0v: .true.;
    	   =namelist:stochastic_physics=rp_lsfc_z0v_max: .true.;
    	   =namelist:stochastic_physics=rp_lsfc_z0v_min: .true.;
`jules_pftparm=dz0v_dh_io` has not yet been ported to LFric apps and therefore cannot be present in the **jules-lfric** trigger list and `namelist:stochastic_physics` is only available to LFRic apps.

#### **jules-um**
	[namelist:jules_vegetation=l_spec_veg_z0]
	trigger=namelist:jules_pftparm=dz0v_dh_io: .false.;
           =namelist:jules_pftparm=z0v_io: .true.;
       	   =namelist:run_stochastic=z0v_rp: .true.;
       	   =namelist:run_stochastic=z0v_rp_min: .true.;
       	   =namelist:run_stochastic=z0v_rp_max: .true.;
`namelist:run_stochastic` is only available to the UM (equivalent to `namelist:stochastic_physics` in LFRic apps).

### Values

As a result of the _configurator_ tool, there is a fundamental difference between LFRic and JULES metadata, concerning the `values=` field. LFRic introduces a key new data-type: the *enumeration*. Enumerations replace integer 'magic-number' inputs, instead using human-readable text-strings in both the metadata and code. This leads to a difference in the `values=` field and an amendment therefore has to be made in the parent metadata file.

### Triggers

`trigger=` fields cannot be shared when the item referenced does not exist in the parent model. For example, `namelist:jules_vegetation=ilayers` in LFRic does not exist as a namelist input yet and is thus not in the metadata (it is currently set as a default in the code). The `namelist:jules_vegetation=can_rad_mod` metadata in [**jules-lfric**](#jules-lfric-1) must have its own `trigger=` field which does not feature `namelist:jules_vegetation=ilayers` and also features the enumeration string values. Similarly, the metadata for `namelist:jules_vegetation=l_spec_veg_z0` in [**jules-lfric**](#jules-lfric-1) and [**jules-um**](#jules-um-1) must have their own trigger field as `namelist:stochastic_physics` is an LFRic apps namelist and likewise `namelist:run_stochastic` is a UM namelist. Unfortunately single triggers cannot be added as an amendment and the whole trigger list needs to be replaced even if there is only one item that is different. As more options are added to the shared metadata then more triggers can also migrate.

### Note

- When making amendments to metadata fields (e.g. `trigger` list) in the parent metadata, the whole field is replaced. Rose cannot make additions to the fields.
- Items that do not feature in **jules-standalone**, **jules-lfric** or **jules-um** are shared in their entirety and do not require amendments.
- Instructions added to the parent metadata will override what is initially imported. 

## `sort-keys` convention

The LFRic format of the sort keys has been adopted and extended. For instance:
	
	sort-key=Panel-A00a
	
* "A" is an uppercase letter associated with the namelist
* "00" is a number associated with the namelist item
* "a" is a lower case letter associated with items triggered by item 00

This makes it easier to add new items that are triggered by existing switches without having to renumber all the sort keys.

# Making changes to **jules-shared**

Please also see the metadata sections in the [Simulation Systems - Developing Your Change](https://metoffice.github.io/simulation-systems/Development/inputs.html) documentation.

As **jules-shared** is imported to both LFRic apps & UM, developments to **jules-shared** need to be picked up from a JULES local clone or branch. Regardless of repository (lfric_apps, um or jules) as the import path is relative to **rose-meta**, the path needs to be explicitly set to run Rose utilities, which require metadata e.g. `rose edit`, `rose app-upgrade`, `rose macro`, on the command line unless using a script which sets the path from **dependencies.yaml**. The most straightforward way for the Rose utilities to pick up **jules-shared** developments is to export the `ROSE_META_PATH` environment variable i.e.
	
	export ROSE_META_PATH=/absolute/path/to/JULES/local/clone/rose-meta
	
and nothing further needs to be done (making sure it's the full path to the **rose-meta** directory). Bearing in mind that the required branch must be the active branch in the JULES local clone. It can also be specified for individual commands using a colon separated list using the "-M/--meta-path=" e.g.:
	
	rose app-upgrade -M rose-meta:/absolute/path/to/JULES/local/clone/rose-meta -C rose-stem/app/um_ga7_amip -a vnY.Y_txxxx
	
However, there are certain Rose utilities, e.g. `rose metadata-check`, that does not take a colon separated list, so the former method is more straightforward.

## Checking metadata changes

It is useful to check metadata changes on the command line before running the Rose stem tests. If you see the following, it may mean that you are not pointing to the correct combination of sources or the wrong directory:
```
/home/users/username/um_fork/um/rose-meta/um-atmos/HEAD: not a configuration metadata directory.
```

### jules-standalone
In a local clone of the [MetOffice/jules](https://github.com/MetOffice/jules) root directory
```
export ROSE_META_PATH=rose-meta
rose metadata-check -C rose-meta/jules-standalone/HEAD/
```
### jules-lfric
In the root directory of an [MetOffice/lfric_apps](https://github.com/MetOffice/lfric_apps) local clone ensuring the active branches are correct.
```
export ROSE_META_PATH=rose-meta:/absolute/path/to/JULES/local/clone/rose-meta
rose metadata-check -C applications/jules/rose-meta/lfric-jules/HEAD/
rose metadata-check -C applications/lfric_atm/rose-meta/lfric-lfric_atm/HEAD/
```
### jules-um
In the root directory of a [MetOffice/um](https://github.com/MetOffice/um) local clone ensuring the active branches are correct.
```
export ROSE_META_PATH=rose-meta:/absolute/path/to/JULES/local/clone/rose-meta
rose metadata-check -C rose-meta/um-atmos/HEAD/
```
# Implications for users & developers

## Users

The only impact that users should see is the relative location of the panels within the GUI move while the migration takes place as a result of sort-key changes.

## Developers

When developers are making metadata changes in a migrated namelist, they will need to consider whether the change should be in **jules-standalone**, **jules-um** or the appropriate shared metadata file under **jules-shared**. While the project is ongoing please contact @maggiehendry for advice. Where these namelist are imported to the parent metadata (**jules-lfric**, **jules-standalone** or **jules-um**), science options that are not being made available to the parent model must explicitly be made unavailable both in the metadata using `l_jules_parent` (LFRic apps for technical reasons has it's own version in **jules-lfric**) and in the code using the appropriate routine:

	src/control/lfric/check_unavailable_options_mod.F90
	src/control/standalone/check_unavailable_options_mod.F90
	src/control/um/check_unavailable_options_mod.F90
Science options should not appear to be available when they are not. Conversely, when making science options available, these need to be removed.

When using Rose utilities on the command line, the `ROSE_META_PATH` environment variable will need to be set as described in [Making changes to **jules-shared**](#making-changes-to-jules-shared).

### Required LFRic app changes

The configurator tool uses the metadata to create routines to read the namelists into LFRic apps. JULES namelist items must be plumbed from the LFRic apps JULES interface to the modules used in the JULES respository in [interfaces/jules_interface/source/support/jules_physics_init_mod.f90](https://github.com/MetOffice/lfric_apps/blob/main/interfaces/jules_interface/source/support/jules_physics_init_mod.f90) or in its subroutines [<jules_namelist>_init_mod.f90](https://github.com/MetOffice/lfric_apps/tree/main/interfaces/jules_interface/source/support) (`jules_physics_init` is in the process of being modularised).

### Testing

Even though the metadata is contained in the JULES repository, changes to **jules-shared** or parent metadata files will require Rose stem testing of any model that imports them just as any changes to shared code requires the Rose stem of the parent model to be run. Upgrade macros are not imported to the parent repositories so individual upgrade macros are still required. Add your JULES branch to the **dependencies.yaml** in the root directory of the local clone where the Rose stem is run from (see [Multi-Repository Testing](https://metoffice.github.io/simulation-systems/Development/TestSuites/multi-repo_testing.html)).

* Changes to **jules-standalone** including changes to imported files.
	* See import statement at the top of **rose-meta/jules-standalone/HEAD/rose-meta.conf** for list of imported **jules-shared** metadata.
	* JULES upgrade macro if required is **[jules/rose-meta/jules-standalone/versions.py](https://github.com/MetOffice/jules/blob/main/rose-meta/jules-standalone/versions.py)**.
	* Follow instructions [Testing JULES](https://metoffice.github.io/simulation-systems/Development/TestSuites/jules.html) for testing in a local clone of [MetOffice/jules](https://github.com/MetOffice/jules).
* Changes to **jules-lfric** including changes to imported files.
	* See import statement at the top of **rose-meta/jules-lfric/HEAD/rose-meta.conf** for list of imported **jules-shared** metadata.
	* LFRic apps upgrade macro if required is **[lfric_apps/interfaces/jules_interface/rose-meta/jules-lsm/versions.py](https://github.com/MetOffice/lfric_apps/blob/main/interfaces/jules_interface/rose-meta/jules-lsm/versions.py)**.
	* Follow instructions [Testing LFRic Apps](https://metoffice.github.io/simulation-systems/Development/TestSuites/lfric_apps.html) for testing in a local clone of [MetOffice/lfric_apps](https://github.com/MetOffice/lfric_apps).
* Changes to **jules-um** including changes to imported files.
	* See import statement at the top of **rose-meta/jules-um/HEAD/rose-meta.conf** for list of imported **jules-shared** metadata.
	* UM upgrade macro if required is **[um/rose-meta/um-atmos/versions.py](https://github.com/MetOffice/um/blob/main/rose-meta/um-atmos/versions.py)**.
	* Follow instructions [Testing the UM](https://metoffice.github.io/simulation-systems/Development/TestSuites/um.html) for testing in a local clone of [MetOffice/um](https://github.com/MetOffice/um).

# Future plans

This is a pathway to methodically consolidate and migrate metadata until we have one shared source existing in the JULES repository with minimal parent amendments. All the JULES metadata, after [PR:#155](https://github.com/MetOffice/jules/pull/155), will reside in the JULES repository with the majority in [**jules-shared**](https://github.com/MetOffice/jules/tree/main/rose-meta/jules-shared). The metadata left to migrate are those that have been partially ported to LFRic apps (indicated in the **jules-shared** [list](#jules-shared)) and `jules_triffid` which requires some consolidation to migrate. These will be dealt with in a series of tickets; one ticket per namelist.

The shared metadata solution will also be rolled out to Rivers-standalone. As parts of the standalone IO is shared between Rivers-standalone and JULES-standalone, the IO will be moved to another metadata subdirectory with one file per namelist in a similar way to **jules-shared** to allow individual namelists to be imported as required.

Magic numbers may be replaced in JULES standalone metadata and module interface to have string quantities, although integers would still be used in the code as in LFRic apps. This would remove more magic numbers from JULES and also mean that trigger fields containing magic numbers would no longer need to be amended in the parent metadata.