The `ssh` feature allows you to configure the SSH settings for a switch and/or router.

## SSH settings
~~~ yaml
ssh:
  domain: cisco.com
  account:
    - username: cisco
      password: cisco
    - username: test
      password: test
  vty: 15
  encryption: 2048
  version: 2
  timeout: 30
  auth_retries: 3
~~~