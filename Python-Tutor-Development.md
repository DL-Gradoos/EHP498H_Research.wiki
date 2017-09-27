[Python Tutor Overview for Developers](https://github.com/pgbovine/OnlinePythonTutor/blob/master/v3/docs/developer-overview.md)

[List of product ideas from their github](https://github.com/pgbovine/OnlinePythonTutor/blob/master/v3/docs/project-ideas.md)
* Pure Python backend
* HTML/CSS/JavaScript frontend
* pg_logger.py and pg_encoder.py are the main files for modifying the backend
* Generate_json_trace.py can be run on a python file to generate a trace for the input file
* Main function in pg_logget.py is exec_script_str

`def exec_script_str(script_str, cumulative_mode, finalizer_func):`

* Here is an example of the usage of the function

``` 
    # simplified version of generate_json_trace.py
    import pg_logger, json
    
    def json_finalizer(input_code, output_trace):
      ret = dict(code=input_code, trace=output_trace)
      json_output = json.dumps(ret, indent=2)
      print(json_output)

    pg_logger.exec_script_str(open("example.py").read(), False, json_finalizer)
```
* This script does the following:
  * Opens example.py
  * Reads its contents into a string
  * Passes string through exec_script_str
  * json_finalizer inserts both inputs both parameters into a dict
  * Encodes the dict as a JSON object
  * Prints out JSON object to stdout

```
def exec_script_str(script_str, cumulative_mode, finalizer_func):
  logger = PGLogger(cumulative_mode, finalizer_func)
  try:
    logger._runscript(script_str)
  except bdb.BdbQuit:
    pass
  finally:
    logger.finalize()
```
* This script runs the user's program using the PGLogger and calling _runscript on it
* The finalize method processes the trace and calls finalizer_func
* PGLogger is a subclass of [bdb.Bdb](http://docs.python.org/library/bdb.html#bdb.Bdb)
* As the user's program runs, bdb pauses execution at every function call, return, exeption, and single-line step
* Then, transfers control to PGLogger, and all handlers go to one giant method called interaction (regardless of the cause of the pause)
* During the call to interaction, the backend creates a trace entry for the current program state, and appends the trace onto self.trace

`self.trace.append(trace_entry)`
* In the end, self.trace contains as many entries are there are "steps" in the program
* [This document](https://github.com/pgbovine/OnlinePythonTutor/blob/master/v3/docs/opt-trace-format.md) describes the format of an execution trace
* To test backend, go into v3/tests/ and run run-all-tests.sh
* There is no information provided on hacking the frontend
