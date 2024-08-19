1. Thread Group
2. Sampler -> Http Request
   - Server Name or IP
   - Path (page1.html)
3. Sampler -> Http Request
   - Server Name or IP
   - Path (page2.html)
4. Sampler -> Http Request
   - Server Name or IP
   - Path (page3.html)
5. Assertions -> Response Assertion
   - Click Reponse Code
   - Click Equals
   - Pattern to Text -> 200
6. Listener -> View Result Tree
7. Run -> Yes (save) -> abcde.jmx
8. Thread Group -> Number of Threads (users) -> 20
9. Save
10. Goto CLI -> jmeter/bin
11. Syntax
```
jmeter -n -t <location of jmeter script> -l <location of result file> -e -o <output folder for report dashboard>

-n (--nongui) -> non gui mode
-t (--testfile) -> location of jmeter script
-l (--logfile) -> location of result file () (empty csv file)
-e (--reportatendofloadtests) -> generate report dashboard after load test
-o (--reportoutputfolder) -> output folder for report dashboard
```
9. Run command
```
#macOS
sh jmeter -n -t /Users/zhamri/abcde.jmx -l /Users/zhamri/result1.csv -e -o /User/zhamri/JmeterHtmlReport

#windows
jmeter -n -t /Users/zhamri/abcde.jmx -l /Users/zhamri/result1.csv -e -o /User/zhamri/JmeterHtmlReport
```
Note: 
1. jmeter/bin/user.properties
   - can change apdex_satisfied_threshold=500
   - can change apdex_tolerated_threshold=1500
1. jmeter/bin/reportgenerator.properties
   - can change more parameters
