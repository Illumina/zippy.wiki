Want to make a new ZIPPY module?  Awesome!  Here's what you need to know:

- ZIPPY modules are subclasses of ModularRunner
- ZIPPY module names must terminate in Runner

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