# Documentation
* _`Pipeline(self, source, extract, transformations, load)`_
  * A data pipeline. Comprised of a data object (a DataFrame) and a set of Steps.
    * `source`: The data source for the pipeline. Either a DataFrame object or fpath of CSV file to read.
    * `extract`: (Optional) The Step to run for extraction.
    * `transformations`: List of Steps and Transforms to run.
    * `load`: (Optional) The final Step in a pipeline. Should save or pass `Pipeline.data` somewhere.
* _`Step(self, func, *args, **kwargs)`_
  * A function and a set of arguments that are called during `Pipeline.run()`.
* _`Transform(self, func, *args, **kwargs)`_
  * A subclass of `Step`. When run, its function is passed `Pipeline.data` as the first positional argument.
* _`Load(self, func, *args, **kwargs)`_
  * A subclass of `Transform`. It requires a destination keyword argument (indicates where the data will be saved or passed to).