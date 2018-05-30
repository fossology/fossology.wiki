1. Set `ulimit -c unlimited`
1. Edit /etc/sysctl.conf
1. Add/change `kernel.core_pattern = /var/crash/core-%e-%s-%u-%g-%p-%t`
1. `sudo sysctl -p` to verify
1. Files will be created in /var/crash