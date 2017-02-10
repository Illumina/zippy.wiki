Want to make a new ZIPPY module?  Awesome!  Here's what you need to know:

- ZIPPY modules are subclasses of ModularRunner
- ZIPPY module names must terminate in Runner
- ZIPPY modules have three important parks
  - workflow.  The workflow function is where the heavy lifting happens.  The workflow function is passed a pyflow workflowRunner object, which should be used to execute any jobs needed to perform the module's task.
  - dependencies.  The module must be able to determine which of its pyflow tasks are needed for each sample.  By default, setting self.task[sample_id] to be a list of all tasks that sample sample_id depends on is sufficient.  If something more complicated is needed, the function get_dependencies can be overridden.
  - output.  The module must define the function
  `def get_output(self, sample):`
  to return the file or files it produces as output
- The params object contains all the parameters for the class that need to be chosen by the user.  There are two parts of the namespace
  - global.  For example, params.genome refers to the genome fasta file, which is the same for all pipeline modules.
  - local.  Some parameters vary per instance of the module, such as the output directory.  We do some magic so that these parameters can be accessed using the self keyword, e.g., params.self.output_dir.

Let's look at a simple runner:

```
class SubsampleBAMRunner(ModularRunner):
    def get_output(self, sample):
        return os.path.join(self.params.self.output_dir, sample+".sub.bam")

    def workflow(self, workflowRunner):
        self.task = defaultdict(list)
        for sample in self.sample_sheet.get_sample_ids():
            dependencies = self.previous_stage.get_dependencies(sample)                
            bam_file = self.previous_stage.get_output(sample)
            new_bam_file = os.path.join(self.params.self.output_dir, sample+".sub.bam")
            subsample_task.append(self.addTask("subsample{}".format(sample), 'samtools view -s {3}{0} -b {1} > {2}'.format(self.params.self.subsample_fraction, bam_file, new_bam_file, random.randint(0,100000)), dependencies=dependencies))
```