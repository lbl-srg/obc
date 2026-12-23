# This makefile runs the verification tests.
# It is used for the continuous integration testing.
#
UV ?= uv

test-verification:
	$(UV) run --locked --project . python -m unittest test/test_verification_outputs.py
