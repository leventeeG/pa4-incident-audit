# Incident Audit: linkwatch (seed 26)

## Fault 1: uptime_percent divides by zero
Symptom: test_uptime_no_devices failed because function divided by zero when no devices.
Cause: Check used `total < 0` instead of checking if total was 0.
Fix: Changed check to `total == 0` so it returns 0.0 when no devices.
Prevent: Add tests for edge cases before merging.

## Fault 2: status_code returns 500 instead of 503
Symptom: Tests failed because function returned 500 instead of 503 when a device was down.
Cause: Function used the wrong status code.
Fix: Changed `return 500` to `return 503` in linkwatch.py.
Prevent: Run tests in CI to catch incorrect status codes before merging.

## Fault 3: CI reads Python 3.10 as 3.1
Symptom: GitHub Actions job failed because it could not find Python 3.1.
Cause: YAML read 3.10 as 3.1 because the version was not in quotes.
Fix: Added quotes around Python versions in ci.yml.
Prevent: Always use quotes around version numbers in YAML.

## Fault 4: Docker seed label is empty
Symptom: Docker image would have an empty seed label.
Cause: LABEL command was before `ARG SEED=26`, so the variable was not set yet.
Fix: Moved `ARG SEED=26` above the LABEL command in Dockerfile.
Prevent: Put ARG commands before using them and check label with docker inspect.

## Fault 5: Compose uses wrong image tag
Symptom: Image was tagged as seed-33 instead of seed-26.
Cause: Image name was copied from another kit and was not updated.
Fix: Changed image tag in compose.yaml to `bytown-linkwatch:seed-26`.
Prevent: Use one variable for the seed number instead of typing it in multiple files.

## Fault 6: Ansible targets the wrong group
Symptom: Playbook skipped everything because it could not find webservers group.
Cause: site.yml used `hosts: webservers`, but inventory group was named web.
Fix: Changed `hosts: webservers` to `hosts: web` in site.yml.
Prevent: Use `ansible-playbook site.yml --list-hosts` to check correct hosts are selected.

## Fault 7: Start task checks the wrong output file
Symptom: Playbook could start multiple servers, causing an Address already in use error.
Cause: The `creates:` option checked `/tmp/linkwatch.out`, but command created the file in the app folder.
Fix: Changed `creates:` to `"{{ app_dir }}/linkwatch.out"`.
Prevent: Run the playbook twice and check second run makes no changes.

## Fault 8: Jenkins builds before testing
Symptom: Jenkins built Docker image before checking if tests passed.
Cause: Build image stage was before the Test stage.
Fix: Changed order to Install, Test, Build image so failed tests stop pipeline.
Prevent: Keep Jenkins stage order consistent with ci.yml and test before building image.