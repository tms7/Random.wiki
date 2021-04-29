[ansadmin@ol8vm1 ansible]$ ansible localhost -m yum -a "name='*' security=yes" -b
[WARNING]: Platform linux on host localhost is using the discovered Python interpreter at /usr/bin/python3.6, but future installation of
another Python interpreter could change the meaning of that path. See
https://docs.ansible.com/ansible/2.10/reference_appendices/interpreter_discovery.html for more information.
localhost | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.6"
    },
    "changed": true,
    "msg": "",
    "rc": 0,
    "results": [
        "Installed: libldb-2.1.3-3.el8_3.x86_64",
        "Installed: gnutls-3.6.14-8.el8_3.x86_64",
        "Installed: nettle-3.4.1-4.el8_3.x86_64",
        "Installed: ansible-2.9.20-1.el8.noarch",
        "Installed: firefox-78.10.0-1.0.1.el8_3.x86_64",
        "Removed: nettle-3.4.1-2.el8.x86_64",
        "Removed: gnutls-3.6.14-7.el8_3.x86_64",
        "Removed: ansible-2.9.18-2.el8.noarch",
        "Removed: libldb-2.1.3-2.el8.x86_64",
        "Removed: firefox-78.9.0-1.0.1.el8_3.x86_64"
    ]
}
[ansadmin@ol8vm1 ansible]$
[ansadmin@ol8vm1 ansible]$