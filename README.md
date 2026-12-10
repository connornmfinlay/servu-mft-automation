# mft

Python/Selenium automation for the Serv-U managed file transfer (MFT) web UI, used to manage LDAP-backed groups because Serv-U has no API for this. Each script drives a headless Firefox session (via `geckodriver`) to log in, navigate to the relevant admin domain, and manipulate groups:

- `group-creation.py` / `tservu.py` — create an LDAP group with a given name, set its home directory to `/mnt/project_data/<group>/transfer`, grant it directory access, and lock its owner/group ID limits to the project (prod and test/staging variants, targeting different Serv-U admin domain IDs)
- `remove-group.py` — locate and (partially, script is in-progress) remove an LDAP group

## Containers
`rocky/` and `ubuntu/` each contain a `Dockerfile` (production, running `group-creation.py`) and a `tDockerfile` (test, running `tservu.py` against a staging domain). Images install Python 3.11, Firefox, and geckodriver, and run the script as the container entrypoint:

```
docker build -t servu -f rocky/Dockerfile .
docker run servu -g <groupid> -u <username> -p <password>
```

## Other
- `dependencies/` — vendored Firefox and geckodriver archives used by the container builds
