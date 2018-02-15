(As ZIPPY is still evolving, this page is a work in progress.  Features may be added, but all of this syntax should be forwards compatible.)

Here is all of the special syntax that can be used in a params file.

## Top level sections
- wildcards: A dictionary of wildcards.  Wildcards are variables for your parameters file.  For example, if you set "path" : "/path/to/file", then anywhere in your parameters file, you can use the "{path}" macro.  It will be automatically substituted to "/path/to/file" by ZIPPY.
- imports: Contains a list of module names.  These modules will be imported by ZIPPY, and all classes that end in Runner will be available for use as pipeline stages.
- stages: Contains a list of dictionaries.  Each dictionary contains all the parameters needed for a stage

## Subsections of a stage dictionary
- skip: If skip: true, the stage's workflow is not executed.  This can be used for debugging, or when a downstream stage has failed for whatever reason.
- stage: what workflow step will be run.
- identifier: a unique name for disambiguating this instance of the stage.

## Special zippy options

Certain parameters will affect the behavior of zippy:
- zippy_fix_duplicate_sample_names: By default, zippy will raise an error if sample names are identical.  If this variable is true, zippy will, if a run has non-unique sample names, replace them with the sample ids.
