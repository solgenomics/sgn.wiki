# Running Breedbase testing suite

## Using Docker

## Running the tests in a virtual machine

 * The selenium2, fixture-based tests should be run using ```t/test_fixture.pl``` script. 
 * It expects the fixture in ```t/data/fixture/cxgn_fixture.sql``` by default.
 * You also have to run the selenium2 server.
 * Download selenium standalone server from here http://www.seleniumhq.org/download/
 * The selenium server needs to be started using {{{java -jar selenium-server-standalone-X.XX.jar }}}

### Step by Step Guide to Running Tests in VM

 * cd /dir/where/downloaded/selenium_standalone_jar
 * To run Selenium with the browser visible during tests: java -jar selenium-standalone-server-2.53.1.jar
 * Alernatively to run Selenium in headless mode with no browser during tests: xvfb-run -s "-screen 0, 1920x1080x24" java -jar selenium-server-standalone-2.53.1.jar 
 * In an open terminal, cd to cxgn/sgn directory
 * Run all selenium tests: perl t/test_fixture.pl t/selenium2/
 * Run all unit_fixture tests: perl t/test_fixture --noserver t/unit_fixture/
 * Run all unit tests: perl t/test_fixture --noserver t/unit/