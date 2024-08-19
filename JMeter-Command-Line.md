## Why CLI
1. __Performance:__ Running JMeter tests via CLI consumes significantly fewer resources (CPU, memory) than running them via GUI. This is particularly important for large-scale performance tests that require a lot of processing power and memory.

2. __Automation:__ CLI is well-suited for automation. It can be easily integrated into CI/CD pipelines (For example, Jenkins), allowing for automated performance testing as part of the build and deployment processes. CLI commands can be scripted and scheduled to run at specific times or under certain conditions.

3. __Headless Execution:__ CLI allows for headless execution, meaning tests can be run on servers without a graphical environment. This is useful when running tests on remote servers or in cloud environments where a GUI is not available.

4. __Batch Testing:__ With CLI, you can easily run batch tests or multiple test plans in sequence by scripting them. This is more cumbersome to manage via the GUI.

5. __Resource Monitoring:__ CLI mode leaves more resources available for the actual test execution since the GUI does consume memory or CPU. This can lead to more accurate performance test results.

6. __Version Control:__ CLI commands and scripts can be version-controlled, making it easier to track changes, collaborate, and manage different test environments.

7. __Logging and Output Control:__ CLI allows better control over logging and output formats. Test results can be directly output to various formats (e.g., CSV, XML) and processed or analyzed further using other tools.

8. __Scalability:__ Running tests in CLI mode is more scalable, as it can handle more threads and more extensive test scenarios without the overhead of the GUI.

9. __Reduced Human Error:__ With CLI, test configurations are typically handled via scripts or configuration files, reducing the risk of human error that can occur with manual configuration in the GUI.

## Hello World Example

### Using GUI
1. Thread Group
2. Sampler -> Http Request
   - Server Name or IP
   - Path
3. Listener -> View Result Tree
4. Run -> Yes (save) -> abcde.jmx
5. Remove (delete) Listener -> View Result Tree
6. Save

### Using CLI
1. Goto CLI -> jmeter/bin
2. Syntax
```
jmeter -n -t <location of jmeter script> -l <location of result file>

-n -> non gui mode
-t -> location of jmeter script
-l -> location of result file () (empty csv file)
```
3. Run command
```
#macOS
sh jmeter -n -t /Users/zhamri/abcde.jmx -l /Users/zhamri/result1.csv
sh jmeter --nongui --testfile /Users/zhamri/abcde.jmx --logfile /Users/zhamri/result1.csv

#windows
jmeter -n -t /Users/zhamri/abcde.jmx -l /Users/zhamri/result1.csv
```
Note: "-t LAST" will load last used file

4. Other options
```
sh jmeter -h
sh jmeter --help

sh jmeter --\?
```
or
```
bash
sh jmeter --?
exit
```

## References
1. https://jmeter.apache.org/usermanual/get-started.html