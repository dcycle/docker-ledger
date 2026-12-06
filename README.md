Dcycle Docker Ledger
=====

[![GitHub Actions](https://github.com/dcycle/docker-ledger-fork/actions/workflows/config.yml/badge.svg)](../../actions/workflows/config.yml)

Dockerized version of the [Ledger-cli accounting software](https://github.com/ledger/ledger), automatically updated weekly.

Features
-----

* Free and open-source.
* No GUI, this project is strictly command-line.
* Double-entry accounting system: data entry will fail if your numbers do not add up.
* This docker image is automatically rebuilt weekly with the latest code, and made available [on the Docker hub](https://hub.docker.com/r/dcycle/ledger/).

Examples
-----

Download some [example files](https://github.com/dcycle/docker-ledger/tree/master/examples) and run:

    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/sample.dat reg
    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/drewr3.dat reg
    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/sample.dat balance
    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/drewr3.dat balance
    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/drewr3.dat register Groceries
    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/drewr3.dat balance Groceries
    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/drewr3.dat register payee "Organic"
    docker run --rm -v $PWD/examples:/data dcycle/ledger:1 -f /data/drewr3.dat cleared

Resources and links:
-----

* [What if accounting worked like software development? Command-line, double-entry accounting for agencies, Dcycle Blog, March 4, 2019](https://blog.dcycle.com/blog/2019-03-04/accounting/)
* [Ledger 3 manual](https://www.ledger-cli.org/3.0/doc/ledger3.html).
* [dcycle/ledger on the Docker Hub](https://hub.docker.com/r/dcycle/ledger/).
* [dcycle/ledger on the Github](https://github.com/dcycle/docker-ledger/).
* [Command-line, double-entry accounting for agencies](https://blog.dcycle.com/blog/2019-03-04).

This is a random string to trigger rebuilding: D3719779-9F3C-4850-AE35-FC67E39B4C5B
