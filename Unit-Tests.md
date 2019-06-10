Like the official Java driver, the C# driver also derives its **Query Language Tests** from the official [`rethinkdb\test\rql_test`](https://github.com/rethinkdb/rethinkdb/tree/next/test/rql_test) YAML tests.

The C# unit tests have been automatically converted from YAML to C# and reside inside:

* `Source\RethinkDb.Driver.Tests\Generated`

You can simply run all the unit tests in `RethinkDb.Driver.Tests` to test the driver's correctness.

#### Updating Generated Tests
The generated unit tests can be updated. The process for updating the auto-generated unit tests requires `convert_tests.py` from the Java driver source. The following process updates the C# generated tests from YAML files:

1. Checkout the Java driver.
2. Ensure you have `java_term_info.json` (if not read [Getting Started](https://github.com/bchavez/RethinkDb.Driver/wiki/Getting-Started) on how to generate it).
3. Copy our special YAML [**`Test.yaml`**](https://github.com/bchavez/RethinkDb.Driver/blob/master/Source/Templates/CodeGen/Test.yaml) template to the Java driver's `java\template\` directory. The `template\Test.yaml`  file (from our repo) should be alongside `template\Test.java` file in the Java driver folder.
4. Make two edits to `convert_test.py` to ensure the `Test.yaml` file is used when generating test outputs.

	```python
    class TestFile(object): def render(self)
        ....
        self.renderer.render(
            'Test.yaml', //EDIT 1: from Test.java 
            output_dir=self.test_output_dir,
            output_name=self.module_name + '.yaml', //EDIT 2: from .java
            ....
        )
	```

    All we're doing here is using our template instead of
    the Test.java template to output the expected Java lines in ReQL.
5. Next, run `python3 convert_tests.py` in the Java driver's folder. The result of the command will result in a batch of YAML files in `/src/test/java/gen/*.yaml`.
6. Copy `/src/test/java/gen/*.yaml` and overwrite all the YAML files in the C# driver's folder:
 
   * `Source\Templates\UnitTests` 
  
   The fresh YAML files from the Java folder will be base64 encoded to keep non-ASCII characters intact and avoid complex character escape sequences when making the transition.
7. Next, clean up and decode the imported YAML tests by running `build yamlimport` task. The YAML tasks should now be valid YAML tests with correct escape sequences and character encodings.
8. Lastly, run `build testgen` to regenerate the C# tests in `Source\RethinkDb.Driver.Tests\Generated` from the newly imported YAML files.