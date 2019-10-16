## Why Automate Tests?

Automated tests assert software behaviour across multiple platforms, protect the code base against behaviour disrupting modifications and provide some (but not all) documentation for the software.

Automated tests are the base for healthy software growth, it is because of them that developers can safely modify and increment software without the fear that things will break. Without automated tests, it becomes extremely difficult to assert stability and untestable software will get very messy very fast due to the fact that human validation is very time consuming and error-prone.

## Overview

This is an example of how tests are written with the Assertions framework:

```C++
#include <test/assert.h>

using namespace std;

class Developer {
	public:
		string greet (string part_of_the_day) {
			return "good " + part_of_the_day;
		}

		string make_software (string software) {
			if (software == "first program") {
				return "printf(\"Hello World!\\n\");";
			} else {
				return "broken software";
			}
		}
};

begin_tests {
	test_suite("developers are polite") {
		test_case("they greet you in the morning") {
			Developer dev;
			auto greeting = dev.greet("morning");
			assert(greeting, ==, "good morning");
		};

		test_case("they greet you in the evening") {
			Developer dev;
			auto greeting = dev.greet("evening");
			assert(greeting, ==, "good evening");
		};
	}

	test_suite("developers know how to make software") {
		test_case("all of them begin with their first \"Hello World\"") {
			Developer rockerbacon;
			auto rockerbacons_first_program = rockerbacon.make_software("first program");
			assert(rockerbacons_first_program, ==, "printf(\"Hello World!\\n\");");
		};

		test_case("developers make broken software sometimes") {
			Developer rockerbacon;
			auto rest_api = rockerbacon.make_software("REST API in Node.js");
			assert(rest_api, ==, "broken software");
		};
	}
} end_tests;
```

## The Ideal

Because of the high importance of automated testing and the fact that there's no way to deterministically validate the tester software (infinite recursion: what tests the tester?), Assertions defends that a testing framework should __enforce__ good testing practices, not allowing developers to make use of known bad practices. A good testing framework should have the following features:

### Scope Confinement

Tests cannot access or alter the flow of code outside of their scope. This asserts that:

* One test is unable to affect another test's result
* Order dependency between operations is always explicitly defined
* Test validation can be made faster through parallelization - while this is more of a nice bonus it could be an actual requirement for extremely large projects

#### The Assertive Way

There are two main things Assertions does to confine tests to their scope:

* Not allowing the OS to terminate the entire program, terminating broken tests individually instead:

```C++
#include <test/assert.h>

using namespace std;
using namespace chrono;

begin_tests {
	test_suite("test suites are resilient") {
		test_case("tests are terminated in an independant manner") {
			int* invalid_pointer = nullptr;
			*invalid_pointer = 0xDEAD;
		};

		test_case("tests can still pass after an unrelated emergency termination") {
			this_thread::sleep_for(2s);
			assert(true, ==, true);
		};
	}
} end_tests;
```

* Using C++ lambdas, which can be defined in a way that allows test cases to see constant data outside their scope but not mutable data:

```C++
#include <test/assert.h>

begin_tests {
	test_suite("when constant variables are in the external scope") {
		const int constant_variable = 0;

		test_case("a test case can access them") {
			assert(constant_variable, ==, 0);
		};
	}

	test_suite("when mutable variables are in the external scope") {
		int mutable_variable = 1;

		test_case("a test case which access them will break the build") {
			assert(mutable_variable, ==, 1);	// comment this line for the test to pass
		};
	}
} end_tests;
```

### Easy to Extract Test Results

Tests should be easy to build and use for both humans and machines. This asserts that:

* Developers don't spend more time than they need to know if the software works or not 
* It's easy to integrate external tools with the testing software

#### The Assertive Way

Assertions uses an extremely flexible, self-confined and extensible approach when it comes to building and executing tests:
* test.sh script, which automatically builds and executes tests (documentation pending);
* build.sh script, which builds tests (documentation pending);
* Usage of CMake with its standard test features, making it compatible with any CMake tools out-of-the-box;
* Self-contained test output: the test builds have no need for external tools in order to present test information. Test binaries will output human-readable content to STDOUT and machine-readable JSON logs to STDERR (documentation pending). Test binaries will also return the number of failed tests as their exit code;

### Test Specific Syntax

A testing framework should implement its own syntax and provide comprehensible pre-runtime error handling of syntactic errors. This asserts that:

* Software behaviour can be defined in a way that's very easy to read
* The developer is protected from writing tests wrong, having direct indications to errors related to the test code

The Assertions framework defines its syntax through metaprogramming, doing most of what it can to make sure developers get descriptive compile-time errors regarding syntactic mistakes. The best way to see this in action is actually trying Assertions for yourself.

### Binary Test Results

A test either fails or succeeds, tests cannot have any sort of in-between state (skipped, ignored because of failed pre or post executions, etc). This asserts that:

* Tests never generate misreports
* Behaviour definition is clean an well defined

### No Behaviour Redefinition

The testing framework can only extend upon existing behaviour, but not redefine it. This asserts that:

* Developers are forced to write code without too many dependencies, instead of filling the code base with dependencies that are hard to remove down the road.

## Everything from here on out is a rough draft
## Executing Tests

### With the provided script

```
./test.sh [all] | [space separated list of test names]
```
With the paramater _all_, all tests inside _tests_ are executed.

A test name can be one of the following:
* The name of a source file inside _tests_. Eg: test_something.cpp;
* The name of a source file inside _tests_ without the _test\__ prefix and _.cpp_ extension. Eg: something;
* The name of a test binary inside _build_. Eg: test_something;

Usage examples:
```
./test.sh
./test.sh all
```
Both will run all tests
```
./test.sh something
./test.sh test_something
./test.sh test_something.cpp
```
All three will run the test written in _tests/test\_something.cpp_

### Standalone

The generated test binaries can be executed directly. Human-readable content will be output to STDOUT while machine-readable content will be output to STDERR:

```
build/test_binary 2>/dev/null
```
Executes the test and outputs only human-readable content to the terminal
```
build/test_binary 1>/dev/null
```
Executes the test and outputs only machine-readable content to the terminal

Attempting to send both contents to the same sink is undefined behaviour.

#### Machine-Readable Content

Machine-readable content is output by the test program to STDERR in the form of multiple JSON objects, one for each test event.