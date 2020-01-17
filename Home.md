# Welcome to the AliExpressAT Results:

### Serenity report backlog:

"C:\Program Files\Java\jdk1.8.0_161\bin\java.exe" -Dmaven.multiModuleProjectDirectory=C:\AliExpressAT -Xms256m -Xmx512m "-Dmaven.home=C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2018.3.1\plugins\maven\lib\maven3" "-Dclassworlds.conf=C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2018.3.1\plugins\maven\lib\maven3\bin\m2.conf" "-javaagent:C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2018.3.1\lib\idea_rt.jar=8072:C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2018.3.1\bin" -Dfile.encoding=UTF-8 -classpath "C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2018.3.1\plugins\maven\lib\maven3\boot\plexus-classworlds-2.5.2.jar" org.codehaus.classworlds.Launcher -Didea.version=2018.3.6 clean verify
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building Sample Serenity project using JBehave and WebDriver 1.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ AliExpressAT ---
[INFO] Deleting C:\AliExpressAT\target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ AliExpressAT ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\AliExpressAT\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.2:compile (default-compile) @ AliExpressAT ---
[INFO] No sources to compile
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ AliExpressAT ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 2 resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.2:testCompile (default-testCompile) @ AliExpressAT ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 4 source files to C:\AliExpressAT\target\test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.22.1:test (default-test) @ AliExpressAT ---
[INFO] Tests are skipped.
[INFO] 
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ AliExpressAT ---
[WARNING] JAR will be empty - no content was marked for inclusion!
[INFO] Building jar: C:\AliExpressAT\target\AliExpressAT-1.0-SNAPSHOT.jar
[INFO] 
[INFO] --- maven-failsafe-plugin:2.22.1:integration-test (default) @ AliExpressAT ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running org.carlos.alitest.AcceptanceTestSuite
Processing system properties {}
Using controls EmbedderControls[batch=false,skip=false,generateViewAfterStories=true,ignoreFailureInStories=true,ignoreFailureInView=true,verboseFailures=false,verboseFiltering=false,storyTimeouts=300,threads=1,failOnStoryTimeout=false]

(BeforeStories)
[main] INFO net.thucydides.core.steps.ConsoleLoggingListener - 

-------------------------------------------------------------------------------------
     _______. _______ .______       _______ .__   __.  __  .___________.____    ____ 
    /       ||   ____||   _  \     |   ____||  \ |  | |  | |           |\   \  /   / 
   |   (----`|  |__   |  |_)  |    |  |__   |   \|  | |  | `---|  |----` \   \/   /  
    \   \    |   __|  |      /     |   __|  |  . `  | |  |     |  |       \_    _/   
.----)   |   |  |____ |  |\  \----.|  |____ |  |\   | |  |     |  |         |  |     
|_______/    |_______|| _| `._____||_______||__| \__| |__|     |__|         |__|    
                                                                                     
 News and tutorials at http://www.serenity-bdd.info                                  
 Documentation at https://wakaleo.gitbooks.io/the-serenity-book/content/             
 Join the Serenity Community on Rocket Chat at https://serenity-bdd.rocket.chat      
 Serenity BDD Support and Training at http://serenity-bdd.info/#/trainingandsupport  
 Learn Serenity BDD online at http://serenity-dojo.com                               
-------------------------------------------------------------------------------------


[pool-1-thread-1] INFO net.serenitybdd.jbehave.embedders.monitors.ReportingEmbedderMonitor - 262445056story running with path stories/aliexpress_search/LookupForItem.story
[pool-1-thread-1] ERROR net.serenitybdd.jbehave.embedders.monitors.ReportingEmbedderMonitor - can not find any story by path stories/aliexpress_search/LookupForItem.story
Running story stories/aliexpress_search/LookupForItem.story
Lookup for item
(stories/aliexpress_search/LookupForItem.story)
[pool-1-thread-1] INFO net.thucydides.core.steps.ConsoleLoggingListener - Test Suite Started: Lookup for item
Scenario: custom search and validation
[pool-1-thread-1] INFO net.thucydides.core.steps.ConsoleLoggingListener - 
 _____ _____ ____ _____   ____ _____  _    ____ _____ _____ ____  
|_   _| ____/ ___|_   _| / ___|_   _|/ \  |  _ \_   _| ____|  _ \ 
  | | |  _| \___ \ | |   \___ \ | | / _ \ | |_) || | |  _| | | | |
  | | | |___ ___) || |    ___) || |/ ___ \|  _ < | | | |___| |_| |
  |_| |_____|____/ |_|   |____/ |_/_/   \_\_| \_\|_| |_____|____/ 
                                                                  

TEST STARTED: custom search and validation
-------------------------------------------------------------------(stories/aliexpress_search/LookupForItem.story;custom search and validation)
Examples:
Given the user is on the AliExpress home page
When the user looks up for the word 'Iphone'
And the user navigates to <pageN>º page number
And the user search for the <resultNumber> result
Then the user asserts that at least 1 item is able to buy

|pageN|resultNumber|
|2|2|

Example: {pageN=2, resultNumber=2}
Using timeout for story LookupForItem.story of 300 secs.
ene 16, 2020 11:53:35 PM org.openqa.selenium.remote.DesiredCapabilities chrome
INFORMACIÓN: Using `new ChromeOptions()` is preferred to `DesiredCapabilities.chrome()`
[pool-1-thread-1] INFO net.serenitybdd.core.webdriver.driverproviders.ProvideNewDriver - Instantiating driver
[pool-1-thread-1] INFO net.serenitybdd.core.webdriver.driverproviders.ProvideNewDriver - Driver capabilities: Capabilities {acceptInsecureCerts: false, browserName: chrome, goog:chromeOptions: {args: [--enable-automation, --test-type], extensions: []}, platform: ANY, version: }
Starting ChromeDriver 79.0.3945.36 (3582db32b33893869b8c1339e8f4d9ed1816f143-refs/branch-heads/3945@{#614}) on port 35362
Only local connections are allowed.
Please protect ports used by ChromeDriver and related test frameworks to prevent access by malicious code.
ene 16, 2020 11:53:38 PM org.openqa.selenium.remote.ProtocolHandshake createSession
INFORMACIÓN: Detected dialect: W3C

Given the user is on the AliExpress home page






No login required


When the user looks up for the word 'Iphone'



No login required

And the user navigates to 2º page number



image href source found:https://es.aliexpress.com/item/4000022385442.html?algo_pvid=2ebc0249-d77a-4bab-b8f4-f4e6025ef8ef&algo_expid=2ebc0249-d77a-4bab-b8f4-f4e6025ef8ef-1&btsid=aa57f811-b555-48ed-a633-d0fccaa17d47&ws_ab_test=searchweb0_0,searchweb201602_3,searchweb201603_53

And the user search for the 2 result



Item Stock remaining: 1657

Then the user asserts that at least 1 item is able to buy



[pool-1-thread-1] INFO net.thucydides.core.steps.ConsoleLoggingListener - 
        __    _____ _____ ____ _____   ____   _    ____  ____  _____ ____  
  _     \ \  |_   _| ____/ ___|_   _| |  _ \ / \  / ___|/ ___|| ____|  _ \ 
 (_)_____| |   | | |  _| \___ \ | |   | |_) / _ \ \___ \\___ \|  _| | | | |
  _|_____| |   | | | |___ ___) || |   |  __/ ___ \ ___) |___) | |___| |_| |
 (_)     | |   |_| |_____|____/ |_|   |_| /_/   \_\____/|____/|_____|____/ 
        /_/                                                                

TEST PASSED: custom search and validation
----------------------------------------------------------------------------


(AfterStories)

Generating reports view to 'C:\AliExpressAT\target\jbehave' using formats '[stats, console, html, xml, serenityreporter, junitscenarioreporter]' and view properties '{decorateNonHtml=true}'
Reports view generated with 2 stories (of which 0 pending) containing 1 scenarios (of which 0 pending)
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 46.848 s - in org.carlos.alitest.AcceptanceTestSuite
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- serenity-maven-plugin:2.0.48:aggregate (serenity-reports) @ AliExpressAT ---
[INFO] current_project.base.dir: C:\AliExpressAT
[INFO] Generating test results for 1 tests
[INFO] Loading requirements from tag providers :[net.thucydides.core.requirements.PackageRequirementsTagProvider@6550ce46, net.thucydides.core.requirements.FileSystemRequirementsTagProvider@13b29b34]
[INFO] LOADED REQUIREMENTS:
REQUIREMENTS:
    - feature : Aliexpress search {id: Aliexpress search, displayName: 'Aliexpress search', path: aliexpress_search, parent: 'null'}
        - story : Lookup for item {id: src\test\resources\stories\aliexpress_search\LookupForItem.story, displayName: 'Lookup for item', path: aliexpress_search\LookupForItem.story, parent: 'Aliexpress search'}

[INFO] 2 requirements loaded after 46 ms
[INFO] 2 related requirements found after 46 ms
[INFO] Generating test outcome reports: false
[INFO] Starting generating reports after 87 ms
[INFO] Configured report threads: 40
[INFO] Test results for 1 tests generated in 863 ms
[INFO] 
[INFO] --- maven-failsafe-plugin:2.22.1:verify (default) @ AliExpressAT ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 55.311 s
[INFO] Finished at: 2020-01-16T23:54:24-03:00
[INFO] Final Memory: 41M/339M
[INFO] ------------------------------------------------------------------------

Process finished with exit code 0



