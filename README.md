# Azure U-Boot CI Pipeline Test Script

test_ci_simulate.sh simulates what exactly being done via the run-time
generated script during a U-Boot Azure pipline job -
"create_test_py_wrapper_script".

Using this script to test all your changes for U-Boot test hooks, dockerfile,
pytest in a local host before triggering real CI tests on the cloud helps in
speeding up debugging.

Follow below insructions to run the script:

```
# Build your docker image with your updated Dockerfile
sudo docker build --network=host \
	-t <YOUR_DOCKER_HUB_ID>/uboot-ci:<YOUR_TAG> \
	-f tools/docker/Dockerfile .

# Run docker image
sudo docker run --network=host --rm -it \
  -v $PWD:/u-boot \
  -w /u-boot \
  <YOUR_DOCKER_HUB_ID>/uboot-ci:<YOUR_TAG>

# Run the script by
TEST_PY_BD="<BOARD_TYPE>" TEST_PY_ID="--id <BOARD_ID>" \
	TEST_PY_TEST_SPEC="<TESTCASE_NAME>" \
	TEST_HOOKS_GIT="<YOUR_TEST_HOOK_GIT_ADDR>" \
	TEST_HOOKS_BRANCH="<YOUR_TEST_HOOK_BRANCH_NAME>" \
	./test_ci_simulate.sh
```

You can just run `./test_ci_simulate.sh` with below default env settings:

```
# TEST_PY_BD="qemu_arm64"
# TEST_PY_ID="--id fw_handoff_tfa_optee"
# TEST_PY_TEST_SPEC="test_fw_handoff"
# TEST_HOOKS_GIT="https://github.com/raymo200915/u-boot-test-hooks.git"
# TEST_HOOKS_BRANCH:="eventlog_handoff_v2"
```
