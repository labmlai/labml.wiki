## Cleanup the logger API

Mainly removing confusion with `logger.monitor`, 'logger.iterator`, `logger.clear_line`, `logger.print_global_step`, etc.
Planning to come up with a simpler API that's a lot easier to understand and have fewer lines of code.

## Cleanup the Experiment API

There are a few unnecessary calls like
```python
progress_dict = logger.get_progress_dict(global_step=global_step)
EXPERIMENT.save_progress(progress_dict)
```

Can merge the two calls into one and make it cleaner.

## Make saving in python header files optional

## Improve visualization API

## Save git diffs if repo is dirty