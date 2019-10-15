## Motivation

Automated tests assert the software behaviour across multiple platforms, protects the code base against behaviour disrupting modifications and provide some (but not all) documentation for the software. All software should employ automated testing, no matter the size, purpose or environment.

## The Assertive-Ideal

Assertions provides an [assertive-ideal](Motivation) for writing automated tests through a set of rules that enforce good test writing practices. Note that not all technologies have the needed features for enforcing all the rules, but all technologies should be able to employ great [non-assertive-ideal](Motivation) tests, at the very least the rules can be employed as non-enforced practices.

### Scope Confined Tests

Tests cannot access or alter the flow of code outside of their scope. This asserts that:

* One test is unable to affect another's result
* Order dependency between operations is always explicitly defined
* Test validation can be made faster through parallelization

### Self Contained Test Builds

Tests cannot require external tools and the source code cannot have dependencies related to the test code. "External tools" excludes language build software and includes test specific transpilers. This asserts that:

* The development, build, integration and production environments are independent

### Machine-Readable Logs

Tests should not only provide human readable content, but also machine readable content. This asserts that:

* External tools can analyze test execution

### Test Specific Syntax

A declarative syntax must be used for writing tests, and the tool providing said syntax should have comprehensible pre-runtime error handling of syntactic errors. This asserts that:

* The declarative nature of writing behaviour definition is not disturbed by a language's imperative syntax
* Errors unrelated to the software behaviour can be quickly identified by developers

## Writing Tests

```C++
#include <test/assert.h>

#define FIXTURE 10

begin_tests {
	test_suite("assert mathematical constants") {
		test_case("best practice, literal fixture") {
			double pi = 3.1415;
			assert(pi, ==, 3.1415);
		};

		test_case("good practice, constant fixture. failure message won't look as nice, though") {
			double e = 2.7182;
			const double expected_value = 2.7182;
			assert(e, ==, expected_value);
		};

		test_case("failure message for when using a literal fixture") {
			double pi = 3.1415;
			assert(pi, !=, 3.1415);
		};

		test_case("failure message for when using a constant fixture") {
			double e = 2.7182;
			const double expected_value = 2.7182;
			assert(e, !=, expected_value);
		};

		test_case("bad practice, mutable fixture") {
			double laplace_limit = 0.6627;
			double mutable_fixture = 0.6627;
			mutable_fixture -= 0.02;
			assert(laplace_limit, ==, mutable_fixture);
		};

		test_case("won't even build when trying to assert without a logic operator, so I commented it out") {
			//double golden_ration = 1.618;
			//assert(golden_ration, -, 1.618);
		};

	}

	test_suite("test cases are independent") {
		//int mutable_value = 0;

		const int unchangeable_value = 0;

		test_case("won't even build, so I commented stuff out") {
			//assert(mutable_value, ==, 0);
		};

		test_case("const preserves test case independence, but where was unchangeable_value defined?") {
			assert(unchangeable_value, ==, 10);
		};

		test_case("won't terminate the proccess") {
			int* invalid_pointer = nullptr;
			*invalid_pointer = 0xDEAD;
			assert(*invalid_pointer, ==, 0xDEAD);
		};

		test_case("waits for the segmentation fault and still succeeds after that") {
			using namespace std::chrono;
			std::this_thread::sleep_for(3s);
			assert(2, ==, 2);
		};

		test_case("what do these labels mean? where was FIXTURE defined?") {
			int generic_value = 2;
			assert(generic_value, ==, FIXTURE);
		};
	}
} end_tests;
```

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